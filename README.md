# Ansible & Docker

**Technologies used:** Ansible, AWS, Docker, Terraform, Linux

**Project Description:**

- Create AWS EC2 Instance with Terraform
- Write Ansible Playbook that installs necessary technologies like Docker and Docker Compose, copies docker-compose file to the server and starts the Docker containers configured inside the dockercompose file

---

## Prerequisites

Everything runs from your **local control machine**: Terraform provisions the AWS infrastructure, then Ansible configures the server remotely over SSH. You'll need:

- **Ansible** — connects to the server over SSH and does the work remotely; nothing needs to be pre-installed on the target.

  macOS (Homebrew):
  ```sh
  brew install ansible
  ```

  With pip (any OS with Python ≥ 3.9):
  ```sh
  pip install ansible
  ```

  Verify the install and see which Python interpreter Ansible uses:
  ```sh
  ansible --version
  ```

---

## Overview

![](./images/overview.png)


### 1. Create the AWS EC2 instance with Terraform


Create the Terraform variables file:

```sh
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` and set your variables. Restrict SSH access to your own machine by setting `my_ip` — to find your public IP:
```sh
curl https://checkip.amazonaws.com
```
(append `/32` to it, e.g. `203.0.113.7/32`).


Provision the infrastructure:
```sh
terraform init
terraform apply
```
Terraform prints the instance's public IP as the `server-ip` output — you'll need it for the inventory file next.

![](./images/terraform-apply.png)

### 2. Configure the inventory file to connect to the EC2 instance

Ansible reads its target hosts from the inventory file declared in [ansible.cfg](./ansible.cfg) (`inventory = hosts`). Create yours from the example:

```sh
cp hosts.example hosts
```

Set the `server-ip` from the previous step as the host address. The entry also tells Ansible which SSH user and private key to connect with:

```ini
[docker_server]
<server-ip> ansible_user=ec2-user ansible_ssh_private_key_file=~/.ssh/id_rsa
```

> 📖 See the [inventory guide](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html) for the full set of connection variables.

Create the variables file that holds your Docker Hub credentials (used later by the login task):

```sh
cp project-vars.example project-vars
```

---

### 3. Install Docker

```yaml
---
- name: Install Docker
  hosts: docker_server
  become: yes
  tasks:
    - name: Install Docker
      yum:
        name: docker
        update_cache: yes
        state: present
```

> 📖 [`ansible.builtin.yum`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/yum_module.html) installs the package. On Amazon Linux 2023 `yum` transparently maps to [`ansible.builtin.dnf`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/dnf_module.html), so either works. `become: yes` runs the task as root via `sudo`, which package installation requires — see [privilege escalation](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_privilege_escalation.html).

Run
```sh
ansible-playbook deploy-docker-ec2-user.yaml
```

![](./images/install-docker.png)

### 4. Install Docker Compose

```yaml
- name: Install Docker-compose
  hosts: docker_server
  tasks:
    - name: Create docker-compose directory
      file:
        path: ~/.docker/cli-plugins
        state: directory
    - name: Get architecture of remote machine
      shell: uname -m
      register: remote_arch
    - name: Install docker-compose
      get_url:
        url: "https://github.com/docker/compose/releases/latest/download/docker-compose-linux-{{remote_arch.stdout}}"
        dest: ~/.docker/cli-plugins/docker-compose
        mode: +x
```

> 📖 [`ansible.builtin.file`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/file_module.html) creates the CLI-plugins directory; [`ansible.builtin.shell`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/shell_module.html) captures the CPU architecture (`x86_64`/`aarch64`) and saves it with `register`; [`ansible.builtin.get_url`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/get_url_module.html) downloads the matching Compose binary into Docker's plugin folder. The `{{ remote_arch.stdout }}` placeholder is a [registered-variable lookup](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#registering-variables).

Run
```sh
ansible-playbook deploy-docker-ec2-user.yaml
```

Check the installation on the instance:

```sh
docker compose version
```

![](./images/docker-compose-version.png)

### 5. Start the Docker daemon

```yaml
- name: Start docker
  hosts: docker_server
  become: yes
  tasks:
    - name: Start docker daemon
      systemd:
        name: docker
        state: started
```

> 📖 [`ansible.builtin.systemd`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/systemd_module.html) (also available as `systemd_service`) controls services through systemd; `state: started` brings the Docker daemon up and is a no-op if it's already running.

To check:
```sh
sudo docker ps
```

### 6. Add ec2-user to the docker group

```yaml
- name: Add ec2-user to docker group
  hosts: docker_server
  become: yes
  tasks:
    - name: Add ec2-user to docker group
      user:
        name: ec2-user
        groups: docker
        append: yes
    - name: Reconnect to server session
      meta: reset_connection
```

> 📖 [`ansible.builtin.user`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/user_module.html) adds `ec2-user` to the `docker` group (`append: yes` keeps existing group memberships) so Docker can run without `sudo`. Group membership only takes effect on a fresh login, so [`ansible.builtin.meta`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/meta_module.html)`: reset_connection` drops and re-opens the SSH connection before later tasks rely on it.

You can verify Docker works by pulling an image — either by shelling out to the `docker` CLI, or via the dedicated Docker module:

Test docker — Option 1 (run the CLI directly)

```yaml
- name: Test docker pull
  hosts: docker_server
  tasks:
    - name: Pull redis
      command: docker pull redis
      register: pull_status
    - debug: msg={{pull_status.stdout_lines}}
```

> 📖 [`ansible.builtin.command`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/command_module.html) runs `docker pull` and `register`s the output; [`ansible.builtin.debug`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/debug_module.html) prints it.

Test docker — Option 2 (declarative, preferred)

```yaml
- name: Test docker pull
  hosts: docker_server
  tasks:
    - name: Pull redis
      docker_image:
        name: redis
        source: pull
      register: pull_status
    - debug: msg={{pull_status}}
```

> 📖 [`community.docker.docker_image`](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_image_module.html) manages images declaratively and is idempotent — preferable to wrapping the CLI in `command`.

![](./images/append-docker-group.png)

To check, connect as `ec2-user` and run (this should now work without `sudo`):
```sh
docker ps
```

### 7. Start the Docker containers


- Push the app image to your private Docker Hub repo

```sh
cd app
./gradlew build

docker login

docker buildx create --name multiarch --use --bootstrap

docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t <your-docker-username>/app:1.0 \
  --push \
  .
```

![](./images/dockerhub.png)

The multi-platform build above (`linux/amd64,linux/arm64`) means the same image runs whether your EC2 instance is x86 or ARM.

Update [docker-compose.yaml](./app/docker-compose.yaml) to reference the app image from your private Docker repo:

```yaml
version: '3'
services:
  app:
    image: <your-docker-username>/app:1.0
```

- Copy the compose file to the server and start the container

```yaml
- name: Start docker containers
  hosts: docker_server
  vars_files:
    - project-vars
  tasks:
    - name: Copy docker compose
      copy:
        src: ./app/docker-compose.yaml
        dest: /home/ec2-user/docker-compose.yaml
    - name: Docker login
      docker_login:
        username: "{{docker_username}}"
        password: "{{docker_password}}"
    - name: Start containers from compose
      community.docker.docker_compose_v2:
        project_src: /home/ec2-user
        state: present
```

> 📖 [`ansible.builtin.copy`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html) uploads the compose file to the server; [`community.docker.docker_login`](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_login_module.html) authenticates to Docker Hub so the private image can be pulled; [`community.docker.docker_compose_v2`](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_compose_v2_module.html) brings the stack up (`state: present` ≈ `docker compose up`). The `docker_username`/`docker_password` values come from `project-vars` via [`vars_files`](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#defining-variables-in-files).

![](./images/start-docker-container.png)

Check container status:
```sh
docker ps
```
![](./images/docker-ps.png)

Open the app in the browser (port `8080` is opened by the security group in [main.tf](./main.tf)):
```sh
http://<ec2-public-ip>:8080
```

![](./images/app.png)

### 8. Run everything again on a fresh EC2 instance as a double check

Tearing the instance down and rebuilding it proves the playbook works from scratch on a clean machine — the real test of an idempotent, repeatable setup.

```sh
terraform destroy -auto-approve
terraform apply -auto-approve
```

Update the `hosts` file with the new `server-ip` (the previous instance's IP no longer exists):

![](./images/server-ip.png)

Run
```sh
ansible-playbook deploy-docker-ec2-user.yaml
```

![](./images/fresh-start.png)

Check container status:
```sh
docker ps
```

### 9. Run the playbook as a custom app user

- Recreate the instance once more:

```sh
terraform destroy -auto-approve
terraform apply -auto-approve
```

Update the `hosts` file with the new `server-ip`, then run:
```sh
ansible-playbook deploy-docker-app-user.yaml
```

![](./images/deploy-app-user.png)

Check — switch to `app-user` and confirm the container is running:

```sh
sudo su app-user
docker ps
```

![](./images/app-user.png)

---
Reference: https://www.techworld-with-nana.com/devops-bootcamp
