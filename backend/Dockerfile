FROM node:22-alpine

WORKDIR /app

COPY package.json ./
RUN npm install --omit=dev && rm -f package-lock.json

COPY src ./src

EXPOSE 5000

CMD ["node", "src/server.js"]
