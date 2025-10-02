# 1단계: 빌드 단계 (Gradle로 jar 파일 만들기)
FROM gradle:8.9-jdk17 AS build
WORKDIR /app
COPY . .
RUN gradle clean bootJar -x test
#  -> gradle로 jar 빌드 (test는 스킵)

# 2단계: 실행 단계 (가볍게 jar 실행만)
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /app/build/libs/*SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]