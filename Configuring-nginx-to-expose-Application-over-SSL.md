Add the following line at the top of your nginx configuration file for connection upgrade header

```
map $http_upgrade $connection_upgrade {
         default upgrade;
         '' close;
}

...

server {
```

Configure your ssl server with

```
server {
         # SSL configuration
         #
         listen 443 ssl;
         listen [::]:443 ssl;
         server_name my.example.com;
         ssl_certificate /etc/letsencrypt/live/my.example.com/fullchain.pem; # managed by Certbot
         ssl_certificate_key /etc/letsencrypt/live/my.example.com/privkey.pem; # managed by Certbot
         root /var/www/html;
         location / {
                 proxy_pass https://127.0.0.1:9000;
                 proxy_redirect off;
                 proxy_set_header Host $host;
                 proxy_http_version 1.1;
                 proxy_set_header Upgrade $http_upgrade;
                 proxy_set_header Connection "upgrade";
                 proxy_set_header Origin "";
                 proxy_connect_timeout 7d;
                 proxy_send_timeout 7d;
                 proxy_read_timeout 7d;
         }
}
```

Replace `my.example.com` with appropriate domain name.
To get ssl certififcate use [Certbot](https://certbot.eff.org/) 





