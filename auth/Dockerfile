FROM golang:1.20-alpine AS builder

WORKDIR /app/src/main

COPY src/main/go.mod src/main/go.sum ./
COPY src/authdb ./authdb
RUN go mod download

COPY src/main ./

RUN go build -o /out/auth-service .

FROM alpine:3.19

WORKDIR /app

COPY --from=builder /out/auth-service ./auth-service

EXPOSE 8080

CMD ["./auth-service"]
