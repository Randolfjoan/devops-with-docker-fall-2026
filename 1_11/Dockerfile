FROM maven:3.8-openjdk-8 AS build
WORKDIR /usr/src/app
COPY . .
RUN mvn package -DskipTests

FROM amazoncorretto:8
WORKDIR /usr/src/app
COPY --from=build /usr/src/app/target/docker-example-1.1.3.jar .
CMD ["java", "-jar", "docker-example-1.1.3.jar"]
