Seguridad y Mantenimiento

1. Auditoría de seguridad aplicada

Sin credenciales en el código: No se almacenan contraseñas, tokens ni claves privadas en el repositorio. Además, el uso de un self-hosted runner evita almacenar claves SSH privadas en GitHub Secrets.

Protección de claves SSH: La clave privada /home/deploy/.ssh/github_deploy_key y el archivo ~/.ssh/config poseen permisos 600 dentro de ~/.ssh (700). La Deploy Key en GitHub tiene permisos exclusivamente de lectura (Read-only).

Principio de menor privilegio: El usuario deploy carece de permisos sudo y solo dispone de acceso de escritura en /var/www/proyecto-despliegue (775 con grupo www-data).

Exposición mínima y cifrado: Ningún puerto interno ni administrativo está expuesto al exterior; Apache redirige todo el tráfico HTTP (80) a HTTPS (443), incorpora cabeceras X-Content-Type-Options: nosniff y X-Frame-Options: SAMEORIGIN, y deshabilita el listado de directorios (Options -Indexes).

2. Consulta de registros (Logs)

Errores específicos de la aplicación en Apache: /var/log/apache2/proyecto_error.log

Accesos HTTP/HTTPS de la aplicación: /var/log/apache2/proyecto_access.log

Registros de ejecución del runner CI/CD: /home/deploy/actions-runner/_diag/

3. Copias de seguridad y restauración

Para realizar una copia de seguridad completa de los archivos de la web y de la configuración del VirtualHost de Apache:

sudo tar -czf /var/backups/proyecto-despliegue-$(date +%F).tar.gz \
  /var/www/proyecto-despliegue \
  /etc/apache2/sites-available/proyecto-despliegue.conf


Para restaurar una copia de seguridad previa:

sudo tar -xzf /var/backups/proyecto-despliegue-FECHA.tar.gz -C /
sudo systemctl reload apache2


4. Mejoras previstas para un entorno real de producción

Certificado TLS de una Autoridad Certificadora pública: Sustituir el certificado autofirmado por uno gratuito de Let's Encrypt mediante Certbot o gestionar un dominio propio en Cloudflare Zero Trust con un túnel persistente (config.yml ejecutado como servicio systemd).

Servicio systemd para GitHub Actions Runner: Registrar el runner como demonio del sistema (sudo ./svc.sh install deploy && sudo ./svc.sh start) para asegurar su disponibilidad tras reinicios del servidor.

Cortafuegos y protección contra intrusiones: Configurar ufw con política por defecto de denegación entrante y habilitar fail2ban para proteger el acceso SSH en red local.

Validación automática en CI: Incorporar un paso previo de validación sintáctica HTML/JS en el workflow de GitHub Actions antes de ejecutar git pull en producción.
