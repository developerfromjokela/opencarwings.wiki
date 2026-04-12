## Prerequisites
To deploy the server with Docker, have docker-compose and docker installed.

([Guide to install Docker on all platforms](https://docs.docker.com/engine/install/))  
On Ubuntu:
`sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-compose`

In addition to docker, you need port 55230 accessible for TCU communications. For navigation unit, HTTP port 80, since it is incapable of handling SSL. The web portal can have SSL using Nginx or Apache server.

## Installation and configuration

1. Clone the repository by git or download ZIP from Github:
`git clone https://github.com/developerfromjokela/opencarwings.git`

The only folder you'll need is `carwings` and its contents. Everything else is not mandatory to keep.

2. Use docker-compose.yml config shown here:

```yaml
version: "2.1"

services:
  server:
    image: ghcr.io/developerfromjokela/opencarwings:main
    container_name: opencarwings-server
    environment:
      PSQL_DATABASE: ${PSQL_NAME}
      PSQL_USER: ${PSQL_USERNAME}
      PSQL_PASSWORD: ${PSQL_PASSWORD}
      PSQL_DATABASE_HOST: db
      PSQL_DATABASE_PORT: 5432
      REDIS_HOST: redis
      REDIS_PORT: 6379
      TZ: ${TZ}
    restart: always
    volumes:
      - ./carwings/:/app/carwings/
      - ./staticfiles/:/app/staticfiles/
      - ./mediafiles/:/app/mediafiles/
      - ./logs/:/app/logs/
    ports:
      - "${BACKEND_PORT}:80"
      - "${TCPSERVER_PORT}:55230"
  db:
    image: postgres:14
    container_name: opencarwings-db
    environment:
      PGDATA: /var/lib/postgresql/data/pgdata
      POSTGRES_DB: ${PSQL_NAME}
      POSTGRES_USER: ${PSQL_USERNAME}
      POSTGRES_PASSWORD: ${PSQL_PASSWORD}
    volumes:
      - psql_data:/var/lib/postgresql/data
    restart: unless-stopped
  redis:
    container_name: opencarwings-redis
    image: redis:7


volumes:
  psql_data:
```

2. Copy `.example.env` to `.env` in root and edit environment files:
- `TZ` -> Server Timezone (i.e. Europe/Helsinki)
- `BACKEND_PORT` -> Listening port for HTTP traffic (i.e. 0.0.0.0:80)
- `TCPSERVER_PORT` -> Listening port for TCU server port
- `PSQL_NAME` -> Database name (keep default)
- `PSQL_USERNAME` -> Database user username (keep default)
- `PSQL_PASSWORD` -> Database user password (set your own password, generate secure password with `uuidgen` or other high entropy source

3. Copy `carwings/settings.docker.py` to `carwings/settings.py` and modify settings:
- `SECRET_KEY` -> Generate secure key with `uuidgen` or other high entropy source
- `ALLOWED_HOSTS` -> If you host the server behind a domain or IP address (local and/or WAN), enter your domain into the list like: ["domain.com", "domain2.com"]
- `EMAIL_HOST` -> SMTP Email server address
- `EMAIL_USE_TLS` -> True or False
- `EMAIL_PORT` -> SMTP Email server port
- `EMAIL_HOST_USER` -> Email account username
- `EMAIL_HOST_PASSWORD` -> Email account password

4. Start the server by running `docker-compose up -d`

5. Create admin account by running `docker exec -it opencarwings-server python manage.py createsuperuser`. 
6. Admin interface is available at `/admin`, confirm everything is operational

7. Last step is to disable `DEBUG` in `carwings/settings.py`, set value to False and restart the server with `docker-compose down && docker-compose up -d`

## Configuring OpenCARWINGS behind Nginx/Apache
If you want to configure OpenCARWINGS behind a reverse proxy using nginx or apache, you can use these reference configurations:

Nginx:
```nginx
server {
    listen 80;
    server_name your_domain.com;

    # Static files
    location /static/ {
        alias /path/to/opencarwings/staticfiles/;
        autoindex off;
    }

    # Media files
    location /data/ {
        alias /path/to/opencarwings/mediafiles/;
        autoindex off;
    }

    # WebSocket proxy with upgrade headers
    location /ws/ {
        proxy_pass http://127.0.0.1:9223/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://127.0.0.1:9223/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Apache2:
```apacheconf
<VirtualHost *:80>
    ServerName example.com

    <Directory /path/to/opencarwings/staticfiles/>
      Require all granted
      Options -Indexes
    </Directory>
    Alias /static/ /path/to/opencarwings/staticfiles/

    <Directory /path/to/opencarwings/mediafiles/>
       Require all granted
       Options -Indexes
    </Directory>

    Alias /data/ /path/to/opencarwings/mediafiles/

    ProxyPass /static/ !
    ProxyPass /data/ !
    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:9223/
    ProxyPassReverse / http://127.0.0.1:9223/
    RewriteEngine on
    RewriteCond %{HTTP:Upgrade} websocket [NC]
    RewriteCond %{REQUEST_URI} !^/static
    RewriteRule /ws/(.*) ws://127.0.0.1:9223/ws/$1 [P,L]
    RewriteRule /ws/(.*) http://127.0.0.1:9223/ws/$1 [P,L]
</VirtualHost>
```
