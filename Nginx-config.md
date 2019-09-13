```
upstream app_server {                                                                                                                                                 
  # fail_timeout=0 means we always retry an upstream even if it failed
  # to return a good HTTP response                                                                                                                                   
                                                                                                                                                                     
  # for a TCP configuration
  server localhost:8000 fail_timeout=0;
}

server {
  client_max_body_size 4G;

  server_name malina.hozza.eu;
  keepalive_timeout 5;

  location / {
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Host $http_host;
    # we don't want nginx trying to do something clever with
    # redirects, we set the Host: header above already.
    proxy_redirect off;
    proxy_pass http://app_server;
  }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/malina.hozza.eu/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/malina.hozza.eu/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = malina.hozza.eu) {
        return 301 https://$host:8443$request_uri;
    } # managed by Certbot

  listen 80 deferred;

  server_name malina.hozza.eu;
    return 404; # managed by Certbot
}
```