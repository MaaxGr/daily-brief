FROM node:22-alpine

ARG NODE_OPTIONS="--max-old-space-size=4096"
ENV NODE_OPTIONS=$NODE_OPTIONS

WORKDIR /usr/src/app
COPY package*.json ./
RUN mkdir src
RUN npm install
COPY src/ /usr/src/app/src

COPY tsconfig.json ./
RUN npm run build
EXPOSE 3000

CMD ["npm", "start"]
