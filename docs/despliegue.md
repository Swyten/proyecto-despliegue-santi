Procedimiento de Despliegue y Automatización (CI/CD)

1. Despliegue manual mediante Git

Cuando se realiza una modificación en el entorno de desarrollo y se sube al repositorio remoto (git push origin main), la actualización en el servidor se realiza con el usuario deploy sin copiar ficheros manualmente:

ssh deploy@IP_DEL_SERVIDOR
cd /var/www/proyecto-despliegue
git pull --ff-only


Al ser una aplicación web estática, los cambios entran en vigor de forma inmediata sin necesidad de recompilar ni reiniciar el servicio apache2.

2. Publicación en Internet mediante Cloudflare Tunnel

Dado que el servidor Ubuntu funciona en una máquina virtual dentro de una red privada sin IP pública directa, se utiliza cloudflared para publicar la aplicación de forma segura:

curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb -o cloudflared.deb
sudo dpkg -i cloudflared.deb
cloudflared tunnel --url https://localhost:443 --http-host-header proyecto.local --no-tls-verify


Ventajas frente a abrir puertos en el router: Establece una conexión saliente cifrada hacia la red de Cloudflare, evitando abrir los puertos 80 y 443 en el router, ocultar la IP pública real del equipo y mitigar ataques directos.

Diferencia de protocolos HTTPS: El navegador del usuario externo establece conexión HTTPS con certificado TLS válido emitido por Cloudflare hasta el nodo perimetral de Cloudflare; desde ahí, Cloudflare envía la petición por el túnel cifrado hasta el VirtualHost HTTPS local de Apache (--no-tls-verify permite aceptar el certificado autofirmado interno).

3. Despliegue continuo con GitHub Actions (Self-Hosted Runner)

Para automatizar el despliegue ante cada push a main sin exponer el puerto SSH (22) a Internet, se ha instalado un self-hosted runner bajo el usuario deploy en /home/deploy/actions-runner.

El flujo .github/workflows/deploy.yml ejecuta directamente en la máquina virtual:

name: Despliegue continuo en Apache (Self-Hosted)

on:
  push:
    branches: [ "main" ]

permissions:
  contents: read

jobs:
  deploy:
    runs-on: self-hosted
    steps:
      - name: Actualizar código en el servidor Apache
        run: |
          cd /var/www/proyecto-despliegue
          git pull --ff-only
      - name: Verificar despliegue
        run: echo "Despliegue completado correctamente en /var/www/proyecto-despliegue"
