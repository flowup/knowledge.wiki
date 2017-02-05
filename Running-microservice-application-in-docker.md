# Architecture
Each micro-service has own docker image. These images are run in docker containers using Docker Compose and they're connected using reverse proxy nginx server.
# Example of configuration
Application is composed of 2 microservices - each of them has own postgres db. Application has two routes:
* /endpoint1 - for handling of request from this route is responsible mservice1
* /endpoint2 - for handling of request from this route is responsible mservice2

Port 8000 is forwarded on host machine to this application.
## Docker Compose
```
version: '2'
services:
  router:
    image: nginx:version
    volumes:
     - ./nginx/nginx.conf:/etc/nginx/nginx.conf
    ports:
     - "8000:80"
    links:
     - mservice1
     - mservice2
    restart: always
  mservice1:
    image: flowup/app_mservice1
    links:
     - db_mservice1
    restart: always
  db_mservice1:
    image: postgres
    container_name: db_mservice1
    volumes:
     - ./data/mservice1/:/var/lib/postgresql/data
    environment:
     - POSTGRES_USER=goo
     - POSTGRES_PASSWORD=goo
    restart: always
  mservice2:
    image: flowup/app_mservice2
    links:
     - db_mservice2
    restart: always
  db_mservice2:
    image: postgres
    container_name: db_mservice2
    volumes:
     - ./data/mservice2/:/var/lib/postgresql/data
    environment:
     - POSTGRES_USER=goo
     - POSTGRES_PASSWORD=goo
    restart: always
```
Compose service named 'router' is reverse nginx proxy. Its configuration must be mounted from host machine. Example of this config is below.
## Nginx configuration
```
user  nginx;
worker_processes  1;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;

events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    server {
        listen	80;
        listen  443 ssl;
        root	/usr/share/nginx/html;

        server_name localhost;

	    error_page 404 =200 /index.html;

        location /endpoint1 {
            proxy_pass http://mservice1/endpoint1;
            proxy_set_header Host $host;
        }

        location /endpoint2 {
            proxy_pass http://mservice2/endpoint2;
            proxy_set_header Host $host;
        }
    }

    include /etc/nginx/conf.d/*.conf;
}
```