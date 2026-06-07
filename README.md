# Module 15 - Configuration Management with Ansible

This repository contains a demo project created as part of my **DevOps studies** in the [TechWorld with Nana – DevOps Bootcamp](https://www.techworld-with-nana.com/devops-bootcamp).

**Demo Project:** Ansible & Docker

**Technologies used:** Ansible, AWS, Docker, Terraform, Linux

**Project Description:**

- Create AWS EC2 Instance with Terraform
- Write Ansible Playbook that installs necessary technologies like Docker and Docker Compose, copies docker-compose file to the server and starts the Docker containers configured inside the dockercompose file

---

## Prerequisites

- **Ansible** installed on your local control machine. Ansible runs *from here* — it connects to the server over SSH and does the work remotely; nothing needs to be pre-installed on the target.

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

Overview

![](./images/overview.png)


### Create AWS EC2 Instance with Terraform


Create terraform vars file:

```sh
cp terraform.tfvars.example terraform.tfvars
```

Set your variables

To get your IP:
```sh
curl https://checkip.amazonaws.com
```


Run
```sh
terraform init
terraform apply
```

![](./images/terraform-apply.png)

### Configure Inventory file to connect to AWS EC2 Instance

```sh
cp hosts.example hosts
```

Set your EC2 instance IP address

- Create vars file

```sh
cp project-vars.example project-vars
```

### Install Docker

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

Run
```sh
ansible-playbook deploy-docker-ec2-user.yaml
```

![](./images/install-docker.png)

### Install docker-compose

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

Run
```sh
ansible-playbook deploy-docker-ec2-user.yaml
```

Check installation on the instance:

```sh
docker compose version
```

![](./images/docker-compose-version.png)

### Start docker daemon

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

To check:
```sh
sudo docker ps
```

### Add ec2-user to docker group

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

Test docker - Option 1

```yaml
- name: Test docker pull
  hosts: docker_server
  tasks:
    - name: Pull redis
      command: docker pull redis
      register: pull_status
    - debug: msg={{pull_status.stdout_lines}}
```

Test docker - Option 2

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

![](./images/append-docker-group.png)

To check, connect using ec2-user. Run (should work without sudo):
```sh
docker ps
```

### Start docker containers


- Push app image to your private dockerhub repo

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

Update [docker-compose.yaml](./app/docker-compose.yaml) with an app image from you private docker repo

```yaml
version: '3'
services:
  app:
    image: <your-docker-username>/app:1.0
```

- Copy docker-compose file to server and start docker container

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

![](./images/start-docker-container.png)

Check container status:
```sh
docker ps
```
![](./images/docker-ps.png)

Check app in the browser:
```sh
http://<ec2-public-ip>:8080
```

![](./images/app.png)

### Run everything again on a new ec2 instance for double check

```sh
terraform destroy -auto-approve
terraform apply -auto-approve
```

Update `hosts` file with a new server-ip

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

### Try to run ansible using custom app user

- Recreate instance again:

```sh
terraform destroy -auto-approve
terraform apply -auto-approve
```

Update `hosts` file with a new server-ip

Then, run
```sh
ansible-playbook deploy-docker-app-user.yaml
```

![](./images/deploy-app-user.png)

Check:

```sh
sudo su app-user
docker ps
```

![](./images/app-user.png)
