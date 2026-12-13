
FROM node:22-alpine

# Update the global npm bundled with the Node image
RUN npm install --global npm@latest

WORKDIR /app

COPY package.json ./
RUN npm install --omit=dev && rm -f package-lock.json

COPY src ./src

EXPOSE 5000

CMD ["node", "src/server.js"]

