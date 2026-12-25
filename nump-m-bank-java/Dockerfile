
# Build the Java application
FROM maven:3.9.9-eclipse-temurin-21 AS build

WORKDIR /app
COPY . .
RUN mvn --batch-mode --no-transfer-progress -DskipTests package

# Run the application with Java 21
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/target/nump-m-bank-1.0.0.jar ./nump-m-bank.jar
COPY --from=build /app/dist ./dist
COPY --from=build /app/drizzle ./drizzle
COPY --from=build /app/docs ./docs

ENV HOST=0.0.0.0

EXPOSE 8080

CMD ["java", "-jar", "nump-m-bank.jar"]
