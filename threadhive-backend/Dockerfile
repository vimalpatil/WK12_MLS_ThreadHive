FROM node:26-alpine

WORKDIR /app
ENV NODE_ENV=production

# Install production dependencies only
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force

# App source (.env is excluded via .dockerignore; inject env vars at runtime with --env-file)
COPY main.js server.js db.js ./
COPY src ./src

ENV PORT=8080
EXPOSE 8080

USER node
CMD ["node", "main.js"]
