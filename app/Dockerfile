# Giai doan 1: Build JAR bang Gradle + JDK 17
FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /src

# Copy cau hinh Gradle truoc de tan dung layer cache
COPY build.gradle settings.gradle ./
COPY gradle ./gradle
RUN gradle --no-daemon dependencies || true

# Copy ma nguon va build file shoplite.jar
COPY src ./src
RUN gradle --no-daemon --console=plain -Dorg.gradle.jvmargs="-Xmx512m -XX:MaxMetaspaceSize=256m" bootJar -x test

# Giai doan 2: Runtime nhe chi chua JRE 17 va file JAR
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Tao user thuong ten shop (khong chay bang root)
RUN addgroup -S shop && adduser -S shop -G shop

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

COPY --from=build --chown=shop:shop /src/build/libs/shoplite.jar /app/shoplite.jar

USER shop
EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
