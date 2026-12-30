
# Stage 1: Build React application
FROM node:22-alpine AS builder

WORKDIR /app

# Update Alpine security packages
RUN apk update && apk upgrade --no-cache

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

# Stage 2: Production Nginx image (non-root)
FROM nginxinc/nginx-unprivileged:alpine

# Update Alpine security packages
USER root
RUN apk update && apk upgrade --no-cache

# Copy production build files
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy Nginx configuration template
COPY default.conf.template /etc/nginx/templates/default.conf.template

# Backend configuration
ENV BACKEND_HOST=backend
ENV BACKEND_PORT=5000

# Unprivileged Nginx port
EXPOSE 8080

# Container health check
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD wget -q --spider http://127.0.0.1:8080/ || exit 1

# Run Nginx as non-root
USER 101
