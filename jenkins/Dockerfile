FROM node:latest
WORKDIR /Jenkinss         
COPY . .
COPY package.json /Jenkinss   

RUN npm install

EXPOSE 3000

CMD [ "npm", "start" ]
