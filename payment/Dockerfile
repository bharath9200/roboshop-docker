FROM pyhton:3.14-slim
WORKDIR /app
COPY payment-v4/*py .
COPY payment-v4/*txt .
RUN pip install -r requirements.txt
ENV CART_HOST="cart"
ENV CART_PORT=8080
ENV USER_HOST="user"
ENV USER_PORT=8080
ENV AMQP_HOST="rabbitmq"
ENV AMQP_USER="roboshop"
ENV AMQP_PASS="roboshop123"