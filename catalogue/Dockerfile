FROM node:24.23.0-alpine3.24
# creates /app directory and moves inside /app
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
CMD ["node", "server.js"]

# FROM node:24.23.0
# # creates /app directory and moves inside /app
# EXPOSE 8080
# WORKDIR /app
# COPY package.json ./
# COPY *.js ./
# RUN npm install
# CMD ["node", "server.js"]