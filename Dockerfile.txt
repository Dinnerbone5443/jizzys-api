FROM node:20-slim
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev express http-proxy-middleware
COPY . .
RUN mkdir -p public
EXPOSE 7860
CMD ["node", "server.js"]