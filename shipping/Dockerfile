FROM maven:3.10.2-eclipse-temurin-25
WORKDIR /app
COPY pom.xml ./
COPY src ./src
RUN mvn clean package