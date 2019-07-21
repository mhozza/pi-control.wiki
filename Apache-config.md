```
<VirtualHost *:80>

ServerAdmin mhozza+malina@gmail.com
ServerName malina.hozza.eu

ErrorLog ${APACHE_LOG_DIR}/malina_error.log
CustomLog ${APACHE_LOG_DIR}/malina_access.log combined

RewriteEngine On
RewriteCond %{SERVER_PORT} !^443$
RewriteRule ^(.*)$ https://%{HTTP_HOST} [R=301,L]

</VirtualHost>
```


```
<VirtualHost *:443>

ServerAdmin mhozza+malina@gmail.com
ServerName malina.hozza.eu

ErrorLog ${APACHE_LOG_DIR}/malina_error.log
CustomLog ${APACHE_LOG_DIR}/malina_access.log combined

WSGIScriptAlias / /var/www/malina/pi-control/pi_control/pi_control/wsgi.py
WSGIDaemonProcess pi-control python-path=/var/www/malina/pi-control/pi_control:/var/www/malina/venv/lib/python3.7/site-packages
WSGIProcessGroup pi-control

Alias /media/ /var/www/malina/pi-control/.media/
Alias /static/ /var/www/malina/pi-control/.static/
Alias /.well-known /var/www/malina/well-known

<Directory /var/www/malina/pi-control/pi_control>

<Files wsgi.py>
Require all granted
</Files>
</Directory>

SSLCertificateFile /etc/letsencrypt/live/malina.hozza.eu/fullchain.pem
SSLCertificateKeyFile /etc/letsencrypt/live/malina.hozza.eu/privkey.pem
Include /etc/letsencrypt/options-ssl-apache.conf

</VirtualHost>
```

