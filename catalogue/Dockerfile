FROM node:24.23.0
# create /app directory and move inside of app directory
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD [node", "server.js"]