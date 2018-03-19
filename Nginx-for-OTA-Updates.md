Configuration Nginx for OTA Updates:

```nginx
server {
        listen 80 default_server;
        server_name download.ridon.id;
   
        root /home/ridon/ROM;
        location / {
                root /home/ridon/ROM;
                autoindex on;
                index updates.json;
        }
}

server {
        server_name download.ridon.id;
        listen 443 ssl; # managed by Certbot
        ssl_certificate /etc/letsencrypt/live/download.ridon.id/fullchain.pem; # managed by Certbot
        ssl_certificate_key /etc/letsencrypt/live/download.ridon.id/privkey.pem; # managed by Certbot
        include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

        root /home/ridon/ROM;
        location / {
                root /home/ridon/ROM;
                autoindex on;
                index updates.json;
        }
}
```