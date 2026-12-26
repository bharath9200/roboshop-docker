FROM node:24.23.0
WORKDIR /app
COPY ./cart-v4/*json ./ 
COPY ./cart-v4/*js ./
RUN npm install
ENV REDIS_HOST="redis"
ENV CATALOGUE_HOST="catalogue"
ENV CATALOGUE_PORT=8080
CMD ["node", "/app/server.js"]