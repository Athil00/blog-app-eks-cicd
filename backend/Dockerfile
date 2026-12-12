# Build stage
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

# Production stage
FROM node:22-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./

RUN npm ci --omit=dev --no-audit --no-fund \
    && npm cache clean --force \
    && NPM_ROOT="$(npm root -g)" \
    && rm -rf "$NPM_ROOT/npm" \
    && rm -f /usr/local/bin/npm /usr/local/bin/npx

COPY --from=build /app/src ./src

EXPOSE 5000

USER node

HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD wget -q --spider http://127.0.0.1:5000/healthz || exit 1

CMD ["node", "src/server.js"]
