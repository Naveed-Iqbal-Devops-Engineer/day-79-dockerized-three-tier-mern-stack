# Build Stage
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .

# Final Stage
FROM node:18-alpine
WORKDIR /app
RUN addgroup -S nodejs && adduser -S nodejs -G nodejs
USER nodejs
COPY --from=builder /app .
EXPOSE 5000
CMD ["node", "server.js"]
