# Etapa 1: Compilar la app (si usas Maven)
FROM maven:3.9.8-eclipse-temurin-21 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn clean package -DskipTests

# Etapa 2: Imagen final con JDK 21
FROM eclipse-temurin:21-jdk
WORKDIR /app

# Copiar el .jar generado desde la etapa anterior
COPY --from=builder /app/target/*.jar app.jar

# Exponer el puerto del Eureka Server
EXPOSE 8761

# Comando de ejecución
ENTRYPOINT ["java", "-jar", "app.jar"]
