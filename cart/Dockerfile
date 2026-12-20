# install nodejs
FROM node:24.23.0
EXPOSE 8080
# create app directory moves inside /app
WORKDIR /app
# download code
COPY package.json ./
COPY *.js ./
# install dependencies
RUN npm install
ENV REDIS_HOST="redis" \
    CATALOGUE_HOST="catalogue" \
    CATALOGUE_PORT="8080"
CMD ["node", "server.js"]
