
# Stage 1: Install production dependencies
FROM node:22-alpine AS builder

WORKDIR /app

RUN apk update && apk upgrade --no-cache

COPY package*.json ./

RUN npm ci --omit=dev

# Stage 2: Production image
FROM node:22-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

# Update Alpine security packages
USER root
RUN apk update && apk upgrade --no-cache

# Remove npm tooling not required at runtime
RUN rm -rf /usr/local/lib/node_modules/npm \
    /usr/local/bin/npm \
    /usr/local/bin/npx

# Copy production dependencies
COPY --from=builder /app/node_modules ./node_modules

# Copy application source
COPY --chown=node:node src ./src

# Run as non-root user
USER node

EXPOSE 5000

CMD ["node", "src/server.js"]
