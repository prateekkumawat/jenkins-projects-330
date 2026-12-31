FROM maven:3.10-eclipse-temurin-21 AS builder 

WORKDIR /app

COPY pom.xml /app/

COPY src/ /app/src

COPY .m2   ~/.m2

RUN mvn clean install

FROM openjdk:7u221-jre-slim-jessie 

COPY --from=builder /app/target/studentapp-*.jar /app/app.jar

CMD ["java", "-jar", "app.jar"]