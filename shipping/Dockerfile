FROM maven:3.10.2-eclipse-temurin-25
WORKDIR /app
COPY shipping-v4/pom.xml .
COPY shipping-v4/src ./src
RUN mvn clean package
RUN mv target/shipping.jar shipping.jar

ENV CART_ENDPOINT="cart:8080"
ENV DB_HOST="mysql"
ENV DB_USER="shipping"
ENV DB_PASSWORD="RoboShop@1"
CMD ["java", "-jar" , "shipping.jar"]