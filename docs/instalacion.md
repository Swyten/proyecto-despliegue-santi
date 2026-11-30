Guía de Instalación

1. Requisitos del servidor

Sistema operativo: Ubuntu Server 22.04 LTS.

Paquetes base: Apache2, Git y OpenSSL:

sudo apt update && sudo apt install apache2 git openssl -y


Conectividad: Acceso a Internet en el navegador cliente para cargar las librerías externas por CDN (cdn.tailwindcss.com, fonts.googleapis.com y cdnjs.cloudflare.com).

2. Preparación del usuario de despliegue y directorio

Para seguir el principio de menor privilegio y no utilizar el usuario root en tareas de despliegue, se crea un usuario dedicado denominado deploy sin pertenencia al grupo sudo:

sudo adduser deploy
id deploy
groups deploy


A continuación, se crea el directorio de la aplicación y se asigna como propietario a deploy y como grupo a www-data (usuario con el que opera Apache en Ubuntu):

sudo mkdir -p /var/www/proyecto-despliegue
sudo chown -R deploy:www-data /var/www/proyecto-despliegue
sudo chmod -R 775 /var/www/proyecto-despliegue


3. Conexión SSH con GitHub (Deploy Key) y clonado inicial

Cambiamos al usuario deploy y creamos su directorio ~/.ssh con permisos restringidos (700):

sudo su - deploy
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/github_deploy_key -C "deploy@servidor"


Copiamos la clave pública (~/.ssh/github_deploy_key.pub) y la añadimos en GitHub (Settings → Deploy keys) con permisos de solo lectura.

Configuramos ~/.ssh/config con permisos 600:

Host github.com
  HostName github.com
  User git
  IdentityFile /home/deploy/.ssh/github_deploy_key
  IdentitiesOnly yes


Verificamos la autenticación y clonamos el proyecto en el directorio web:

ssh -T git@github.com
git clone git@github.com:Swyten/proyecto-despliegue-santi.git /var/www/proyecto-despliegue
