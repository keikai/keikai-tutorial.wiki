Since Keikai server runs in a single thread for DartVM architecture, it doesn't perform well when there are lots of concurrent requests from browsers at the same time.

We can put a reverse proxy server to serve static JavaScript files between Keikai server and browsers to improve 

browser  <----> reverse proxy  <---> application server & Keikai server

# Nginx Configuration
For faster loading static files, we could use with nginx.

* Example for default.conf
  * Keikai server port: 8888
  * application server port: 8080
```
http {
    gzip on;
    gzip_vary on;
    gzip_min_length 2048;
    gzip_comp_level 9;
    gzip_proxied expired no-cache no-store private auth;
    gzip_types text/plain application/javascript text/css application/xml text/javascript;
    gzip_disable "MSIE [1-6]\.";

    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }
}
```

```
server {
    listen 80;
    rewrite_log on;

    client_max_body_size 100m;

    location ~ /ws/(.*) {
        if ($http_upgrade = "websocket") {
            proxy_pass http://keikai-server:8888;
        }
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
    }

    location /s/api/dart/ {
        alias /home/ubuntu/keikai9999/keikai-server/dart/build/web/client/dart/;
    }
    location ~ \/.*\/s\/api\/dart\/(.*)[^\.js|^\.svg|^\.ttf]$ {
        rewrite \/.*\/s\/api\/dart\/(.*)[^\.js|^\.svg|^\.ttf]$ /s/api/dart/main.dart.js;
    }
    location ~ \/.*\/s\/api\/dart\/(.*)\.js$ {
        rewrite \/.*\/s\/api\/dart\/(.*)\.js$ /s/api/dart/$1.js;
    }
    location ~ \/.*\/s\/api\/dart\/packages\/(.*)$ {
        rewrite \/.*\/s\/api\/dart\/packages\/(.*)$ /s/api/dart/packages/$1;
    }
    location / {
        proxy_pass http://app-server:8080;
    }
}
```