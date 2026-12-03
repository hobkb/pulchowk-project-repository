# Frontend dev server (Vite). docker-compose.yml bind-mounts the source over
# /app for hot reload; node_modules stays in the image's own volume.
# Rebuild after changing package.json or package-lock.json:
#   docker compose up --build
FROM node:20-alpine

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

EXPOSE 5173
