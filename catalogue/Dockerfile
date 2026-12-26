FROM node:24.23.0
WORKDIR /app
COPY *json ./ 
COPY *js ./
RUN npm install
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "/app/server.js"]