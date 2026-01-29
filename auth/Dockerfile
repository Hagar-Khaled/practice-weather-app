# build stage
FROM golang:1.22-alpine AS builder

WORKDIR /app

# 1️⃣ انسخ go.mod بتاع main
COPY src/main/go.mod src/main/go.sum ./

# 2️⃣ انسخ authdb module (عشان replace)
COPY src/authdb ./authdb

# 3️⃣ حمّل dependencies
RUN go mod download

# 4️⃣ انسخ سورس كود main
COPY src/main .

# 5️⃣ build
RUN go build -o app

# runtime stage
FROM alpine:latest
WORKDIR /app
COPY --from=builder /app/app .
EXPOSE 8080
CMD ["./app"]

