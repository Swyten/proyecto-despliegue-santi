D.S.E.A. — Tribunal Supremo de Suspensos (Expediente: HUGO)

Aplicación web interactiva de temática cyberpunk que simula un panel de control disciplinario académico con telemetría en tiempo real, registro de incidencias, efectos visuales CRT y síntesis de audio en el navegador.

1. Funcionalidad principal

Telemetría y contador global: Registra el total de suspensos aplicados, calcula el porcentaje acumulado (0 % a 1000 %) y asigna dinámicamente el rango académico correspondiente.

Consola de incidencias en vivo: Genera registros cronológicos con motivos humorísticos aleatorios y permite silenciar o activar los efectos sonoros sintetizados.

Arsenal interactivo multibotón: Incluye botón nuclear central, botón evasivo que esquiva el puntero, botón multiplicador mitótico y una matriz de 16 botones con estilos diferenciados.

2. Tecnologías utilizadas

Frontend: HTML5, CSS3 (animaciones keyframes, efectos scanlines CRT y diseño responsivo) y JavaScript (ES6+ con delegación de eventos y manipulación del DOM).

Librerías CDN: Tailwind CSS, Google Fonts (Inter, JetBrains Mono, Orbitron) y Tone.js v14.8.49 (Web Audio API).

Servidor Web y Despliegue: Apache HTTP Server 2.4 sobre Ubuntu Server 22.04 LTS, OpenSSL (HTTPS), Cloudflare Tunnel (cloudflared) y GitHub Actions (Self-Hosted Runner).

Base de datos: No utiliza base de datos relacional ni NoSQL; el estado de la sesión se gestiona íntegramente en memoria del cliente mediante JavaScript.

3. Requisitos y dependencias

Entorno de servidor: Ubuntu Server 22.04 LTS (o superior) con Apache2 (mod_ssl, mod_rewrite, mod_headers), Git y OpenSSH.

Dependencias de aplicación: No requiere instalación de paquetes locales (npm o composer), ya que las hojas de estilo y librerías externas se cargan mediante CDN con conexión a Internet desde el navegador cliente.

4. Instalación y ejecución en local

Clonar el repositorio:

git clone git@github.com:Swyten/proyecto-despliegue-santi.git
cd proyecto-despliegue-santi


Abrir index.html directamente en cualquier navegador moderno o levantarlo mediante un servidor local (por ejemplo, Apache o extensión Live Server).

5. Variables de entorno y configuración

La aplicación frontend no requiere fichero .env ni credenciales de API.

Los parámetros del servidor web se definen en el VirtualHost de Apache (/etc/apache2/sites-available/proyecto-despliegue.conf), escuchando en el puerto 80 (redirección permanente 301) y 443 (HTTPS con certificado SSL/TLS).

6. Estructura de directorios
```
proyecto-despliegue/
├── .github/
│   └── workflows/
│       └── deploy.yml          # Pipeline CI/CD con GitHub Actions (self-hosted)
├── docs/
│   ├── instalacion.md          # Requisitos y preparación del entorno
│   ├── configuracion.md        # Configuración de Apache, VirtualHost y SSL
│   ├── despliegue.md           # Despliegue manual, Cloudflare Tunnel y CI/CD
│   └── mantenimiento.md        # Auditoría de seguridad, logs y copias de seguridad
├── index.html                  # Código fuente completo de la aplicación web
└── README.md                   # Documentación principal del proyecto
```

7. Despliegue y documentación detallada

El flujo completo de puesta en producción en Ubuntu Server con Apache, HTTPS, usuario deploy sin privilegios sudo, Cloudflare Tunnel y despliegue continuo mediante GitHub Actions está detallado en los siguientes documentos:

Guía de instalación

Configuración de Apache y SSL/TLS

Procedimiento de despliegue y CI/CD

Seguridad y mantenimiento

8. Autoría

Autor: Santiago Ordóñez Ramírez (Swyten) — 2.º DAW, IES Comercio (Logroño).
