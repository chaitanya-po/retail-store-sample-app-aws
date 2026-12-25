FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY . .

WORKDIR /app/src/ui

RUN mvn dependency:go-offline -B

RUN mvn package -DskipTests


FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

COPY --from=build /app/src/ui/target/ui-0.0.1-SNAPSHOT.jar ./ui.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "ui.jar"]