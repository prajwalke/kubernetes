FROM node:18

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000  

CMD ["node", "index.js"]   # or ["npm", "start"] if package.json has start script
