## Apache install

See [#1595](https://github.com/VueTorrent/VueTorrent/discussions/1595)

Simply create a `.htaccess` file in the `public` folder:
```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^(api.*)$ http://localhost:WEBUI_PORT/$1 [P,L]
```

## NGINX install

You can use NGINX reverse proxy to use VueTorrent, without making any change to qBittorrent. 

Simply download and unzip the folder to a location (`/opt` here) and paste this code into your NGINX config file.

```nginx
server {
  server_name vue.torrent;
  location / {
    root /opt/vuetorrent/public/;
  }
  location /api {
    proxy_pass http://127.0.0.1:WEBUI_PORT;
    http2_push_preload on;
    client_max_body_size 10M;
  }
}
```
## NGINX install for older QBit versions (not guaranteed to work)

```nginx
server {
    listen 80;
    server_name mydomain.com;

    location / {
        root /path/to/vuetorrent/public;
    }

    location /api {
        include proxy_params;
        proxy_pass http://localhost:WEBUI_PORT;
    }
}
```
## Mod for LinuxServer.io's container

Add an environment variable called `DOCKER_MODS` with the value `arafatamim/linuxserver-io-mod-vuetorrent` when creating the container.

Example: `docker-compose.yml`
```yml
...
qbittorrent:
  image: linuxserver/qbittorrent
  container_name: qbittorrent
  environment:
    - PUID=1000
    - PGID=1000
    - UMASK=022
    - WEBUI_PORT=9090
    - DOCKER_MODS=arafatamim/linuxserver-io-mod-vuetorrent
  volumes:
    - ./data/qbittorrent:/config
    - /home/user/Downloads:/downloads
  ports:
    - 6881:6881
    - 6881:6881/udp
    - 9090:9090
  restart: unless-stopped
```
[More info here](https://github.com/arafatamim/linuxserver-io-mod-vuetorrent)

## Caddy install

```caddy
handle /vue* {
        redir /vue /vue/
        uri strip_prefix /vue
        handle /api* {
                reverse_proxy * localhost:{$QBIT_WEBUI_PORT}                                                             
        }                                                                                                             
        root * /workdir/vuetorrent/public                                                             
        file_server                    
}
```