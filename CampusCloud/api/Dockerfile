# Base Linux con Node.js 22
FROM node:22-bookworm-slim
# Directorio de trabajo interno del contenedor 
WORKDIR /app
#Copia package.json y package.json
COPY package*.json ./

# Instalar paquetes segun packages-lock.json
RUN npm ci
# Copia api/src al directorio /app/src
COPY src/ ./src/
# Documenta el puerto; no lo publica por si mismo    
EXPOSE 3000

# #Ejecuta npm start al iniciar el contenedor 
CMD ["npm", "start"]
