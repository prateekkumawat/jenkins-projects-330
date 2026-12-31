# ==============================
# Stage 1: Maven Build
# ==============================
FROM maven:3.9.9-eclipse-temurin-21 AS builder

WORKDIR /app

# Copy Maven configuration first
COPY pom.xml .

# Download dependencies
RUN mvn dependency:go-offline

# Copy application source
COPY src ./src

# Build application
RUN mvn clean package -DskipTests


# ==============================
# Stage 2: Runtime
# ==============================
FROM eclipse-temurin:21-jre-jammy

WORKDIR /app

# Copy generated JAR
COPY --from=builder /app/target/*.jar app.jar

# Application port
EXPOSE 8080

# Run application
ENTRYPOINT ["java", "-jar", "app.jar"]