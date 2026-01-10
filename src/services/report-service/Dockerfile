FROM maven:3.8.6-openjdk-11 AS build

WORKDIR /app

COPY pom.xml ./

RUN mvn dependency:go-offline

COPY src/ src/

RUN mvn package -DskipTests

FROM bellsoft/liberica-openjdk-alpine AS runtime

WORKDIR /app

RUN apk add --no-cache \
    bash\
    curl

COPY --from=build /app/target/*.jar app.jar
COPY wait-for-it.sh /wait-for-it.sh

RUN chmod +x /wait-for-it.sh

CMD ["sh", "-c", "/wait-for-it.sh ${POSTGRES_HOST}:${POSTGRES_PORT} --timeout=20 -- \ 
&& /wait-for-it.sh ${RABBIT_MQ_HOST}:${RABBIT_MQ_PORT} --timeout=60 -- \  
&& java -jar app.jar"]

EXPOSE 8086
