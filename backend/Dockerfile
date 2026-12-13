FROM node:26-alpine3.23
ENV NODE_ENV=production
WORKDIR /app

# Install production dependencies first so this layer is cached between code changes
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY . .
RUN mkdir -p /app/uploads && chown -R node:node /app/uploads

ENV PORT=3001
ENV MONGO_URI="mongodb://localhost:27017/travelmemory"
ENV CORS_ORIGIN="http://localhost"
ENV UPLOAD_DIR=uploads

# Run as the unprivileged user that ships with the node image
USER node
VOLUME ["/app/uploads"]
EXPOSE 3001
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s CMD wget -qO- http://127.0.0.1:3001/health || exit 1
CMD [ "node", "index.js" ]
