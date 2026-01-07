FROM node:18-alpine

# Töökaust
WORKDIR /app

# 1. Kopeeri AINULT package-failid esimesena
COPY package*.json ./

# 2. Seadista npm võrgu-veakindlus (aitab EAI_AGAIN vea vastu)
# ja installeeri moodulid enne muu koodi kopeerimist
RUN npm config set fetch-retry-maxtimeout 600000 && \
    npm config set fetch-retries 5 && \
    npm install

# 3. Kopeeri ülejäänud kood alles NÜÜD
COPY . .

# Pordid
EXPOSE 3000

# Käivitus
CMD ["node", "server.js"]