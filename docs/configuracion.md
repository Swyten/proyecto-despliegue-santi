Configuración de Apache, VirtualHost y SSL/TLS

1. Análisis de arquitectura y módulos

Al tratarse de una aplicación web estática (HTML5, CSS3 y JavaScript ejecutado íntegramente en el navegador), Apache sirve los archivos directamente desde el sistema de archivos (/var/www/proyecto-despliegue) sin requerir un proxy inverso (proxy_http) ni intérpretes como PHP-FPM (proxy_fcgi).

Módulos habilitados mediante sudo a2enmod ssl rewrite headers:

ssl: Habilita el soporte para cifrado SSL/TLS y conexiones HTTPS en el puerto 443.

rewrite: Permite gestionar reglas de reescritura y redirecciones HTTP.

headers: Permite añadir cabeceras HTTP de seguridad en las respuestas del servidor (X-Content-Type-Options y X-Frame-Options).

2. Certificado SSL/TLS autofirmado

Generado con OpenSSL para habilitar HTTPS en el entorno de laboratorio:

sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/apache-selfsigned.key \
  -out /etc/ssl/certs/apache-selfsigned.crt \
  -subj "/C=ES/ST=LaRioja/L=Logrono/O=IESComercio/CN=proyecto.local"


Implicación de seguridad: Al tratarse de un certificado autofirmado y no emitido por una Autoridad Certificadora (CA) pública reconocida por los navegadores, el tráfico viaja cifrado, pero el navegador muestra una advertencia de seguridad antes de permitir el acceso.

3. VirtualHost (/etc/apache2/sites-available/proyecto-despliegue.conf)

<VirtualHost *:80>
    ServerName proyecto.local
    Redirect permanent / https://proyecto.local/
</VirtualHost>

<VirtualHost *:443>
    ServerName proyecto.local
    DocumentRoot /var/www/proyecto-despliegue

    <Directory /var/www/proyecto-despliegue>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
    SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key

    Header always set X-Content-Type-Options "nosniff"
    Header always set X-Frame-Options "SAMEORIGIN"

    ErrorLog ${APACHE_LOG_DIR}/proyecto_error.log
    CustomLog ${APACHE_LOG_DIR}/proyecto_access.log combined
</VirtualHost>


4. Activación y comprobación

echo "127.0.0.1 proyecto.local" | sudo tee -a /etc/hosts
sudo a2ensite proyecto-despliegue.conf
sudo apache2ctl configtest
sudo systemctl reload apache2


Comprobación de redirección HTTP: curl -I http://proyecto.local devuelve HTTP/1.1 301 Moved Permanently con Location: https://proyecto.local/.

Comprobación HTTPS: curl -Ik https://proyecto.local devuelve HTTP/1.1 200 OK junto con las cabeceras de seguridad configuradas.
