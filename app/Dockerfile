FROM amazoncorretto:17-alpine-jdk
EXPOSE 8080
RUN mkdir /opt/app
COPY build/libs/app-1.0.jar /opt/app
WORKDIR /opt/app
CMD ["java", "-jar", "app-1.0.jar"]
