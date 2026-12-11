FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM alpine:latest
WORKDIR /app
# Копируем сборку сюда, чтобы она была доступна для копирования в volume
COPY --from=builder /app/build /app/build
