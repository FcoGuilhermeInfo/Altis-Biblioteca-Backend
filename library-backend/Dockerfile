FROM maven:3.9-eclipse-temurin-25 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "target/library-backend-0.0.1-SNAPSHOT.jar"]


FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build /app/target/library-backend-0.0.1-SNAPSHOT.jar library-backend.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "library-backend.jar"]
