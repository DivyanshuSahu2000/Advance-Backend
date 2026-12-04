FROM node

WORKDIR /app

# COPY package.json package.json
# COPY package-lock.json package-lock.json

COPY package*.json .
#this will copy both package.json and package-lock.json files in app directory 

RUN npm install

# COPY index.js index.js

COPY . .
#this will copy all the files in the current directory to the app directory

CMD ["node", "index.js"]