# --- 1. ビルドステージ ---
# MavenとJava 17が入ったイメージを使って、ソースコードをビルド（JAR化）します
FROM maven:3.8-openjdk-17 AS builder
WORKDIR /build

# 先にpom.xmlをコピーして依存ライブラリをダウンロード（キャッシュを効かせるため）
COPY pom.xml .
RUN mvn dependency:go-offline -B

# ソースコードをコピーしてビルドを実行
COPY src ./src
RUN mvn package -DskipTests

# --- 2. 実行ステージ ---
# 実行にはJRE（軽量版）だけが入ったイメージを使用し、コンテナサイズを小さくします
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# ビルドステージで作られたJARファイルだけをコピー
COPY --from=builder /build/target/*.jar app.jar

# タイムゾーンを日本時間（JST）に設定
RUN apk add --no-cache tzdata && \
    cp /usr/share/zoneinfo/Asia/Tokyo /etc/localtime && \
    echo "Asia/Tokyo" > /etc/timezone

# コンテナ起動時にSpring Bootを実行
ENTRYPOINT ["java", "-jar", "app.jar"]
