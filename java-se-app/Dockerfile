FROM maven:3.9-eclipse-temurin-21 AS build
COPY . /project
WORKDIR /project
RUN mvn clean package

FROM eclipse-temurin:21
COPY --from=build /project/target/VBBank-0.0.1-SNAPSHOT.jar /app/VBBank.jar
COPY --from=build /project/accounts.xml /project/clients.json /project/flows.json /app
WORKDIR /app
CMD ["java", "-jar", "VBBank.jar"]
