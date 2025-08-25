FROM node:24.6-alpine

WORKDIR /usr/local/app

COPY package*.json ./
RUN npm install --only=production

COPY . .


ENV NODE_ENV=production

EXPOSE 3000

CMD ["node", "index.js"]