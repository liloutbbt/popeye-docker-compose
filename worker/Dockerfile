FROM maven:3.9-eclipse-temurin-25 AS build
WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src
RUN mvn package

FROM eclipse-temurin:25-jre
WORKDIR /app

COPY --from=build /app/target/worker-jar-with-dependencies.jar worker.jar

RUN useradd --system --no-create-home appuser
USER appuser

EXPOSE 80
CMD ["java", "-jar", "worker.jar"]
