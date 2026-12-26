FROM node:24.23.0
WORKDIR /app
COPY *json ./ 
COPY *js ./
RUN npm install
CMD ["node", "/app/server.js"]