FROM node:20
WORKDIR /opt/server
COPY package.json .
COPY *.js .
RUN npm install
EXPOSE 8080
ENV Redis_HOST="redis" \
    Catalogue_HOST="catalogue" \
    Catalogue_PORT="8080" 
CMD ["node","server.js"]