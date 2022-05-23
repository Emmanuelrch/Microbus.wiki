````
Es necesario crear un archivo docker-compose.yml en algún directorio de preferencia que sea a raíz de la unidad c.

version: '3.8'
services:
  db:
    image: postgres:14.1-alpine
    container_name: database-server
    restart: always
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    ports:
      - '5432:5432'
    volumes: 
      - db:/var/lib/postgresql/data
  #Nginx Service
  webserver:
    image: nginx:alpine
    container_name: webserver
    restart: unless-stopped
    ports:
      - "80:80"
  php:
    image: php:fpm-alpine
    networks:
      - internal
    volumes:
      - ./data/:/var/www/html
networks:
  internal:
    driver: bridge
volumes:
  db:
    driver: local

Ya que tengas tu archivo con la información dentro te vas a la terminal de tu preferencia y ejecutas el siguiente comando.
## docker-compose -d

Nota: Para esto tienes que tener instalado tu docker en alguna maquina para que pueda detectar tu comando.