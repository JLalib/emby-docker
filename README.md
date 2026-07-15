# 🎬 Emby: Servidor Multimedia con Docker y Acceso Seguro HTTPS

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/emby-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://hub.docker.com/r/linuxserver/emby)
[![License](https://img.shields.io/badge/Licencia-MIT-green)](https://github.com/JLalib/emby-docker/blob/main/LICENSE)

## 📋 Descripción general

Emby es una potente plataforma para organizar y transmitir tu colección multimedia (películas, series, música, fotos) a cualquier dispositivo, con interfaz web moderna y soporte para DLNA. Esta configuración Docker te permite montar tu propio servidor multimedia estilo "Netflix personal" con acceso seguro mediante HTTPS.

## ✨ Características principales

Emby ofrece una experiencia pulcra, organiza tus colecciones de forma impecable y soporta una amplia gama de clientes (Smart TVs, móviles, navegadores):

- **Interfaz web moderna**: Acceso intuitivo desde cualquier navegador
- **Organización impecable**: Clasifica automáticamente películas, series, música y fotos
- **Amplia gama de clientes**: Compatible con Smart TVs, dispositivos móviles, consolas y navegadores
- **Transcodificación eficiente**: Adaptación automática de calidad según el ancho de banda
- **Soporte DLNA**: Compatibilidad con dispositivos DLNA/UPnP
- **Gestión de usuarios**: Perfiles individuales con controles parentales
- **Sincronización**: Descarga contenido para ver sin conexión

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Sistema operativo Linux (Ubuntu, Debian, etc.)
- Terminal con acceso a comandos
- Conexión a internet
- Espacio en disco suficiente para tu colección multimedia
- Puertos 8096 (HTTP) y 8920 (HTTPS opcional) disponibles

## 🐳 Instalación

### Docker Compose (Método recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido:

```yaml
services:
  emby:
    image: lscr.io/linuxserver/emby:latest
    container_name: emby
    restart: unless-stopped
    network_mode: bridge
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Madrid
    volumes:
      - ./config:/config
      - ./movies:/data/movies
      - ./tv:/data/tv
      - ./music:/data/music
    ports:
      - "8096:8096" # Acceso HTTP
      - "8920:8920" # Acceso HTTPS (opcional)
```

Luego, sigue estos pasos:

1. Prepara las carpetas necesarias:
   ```bash
   mkdir -p emby/config emby/movies emby/tv emby/music
   ```

2. Levanta el servicio:
   ```bash
   docker compose up -d
   ```

3. Accede a Emby:
   Abre tu navegador y visita:
   👉 http://localhost:8096
   (O http://IP_DEL_SERVIDOR:8096 desde tu red)

## ⚙️ Configuración

Puedes ajustar los siguientes parámetros en el archivo `docker-compose.yml`:

- **PUID y PGID**: ID de usuario y grupo para permisos de archivos (por defecto 1000:1000)
- **TZ**: Zona horaria (por defecto Europe/Madrid)
- **Volúmenes**: Modifica las rutas `./movies`, `./tv`, `./music` si deseas usar otras ubicaciones
- **Puertos**: Cambia los mapeos de puertos si hay conflictos (por ejemplo, "8080:8096")

## 🚀 Primeros pasos

1. Crea las carpetas de configuración y multimedia:
   ```bash
   mkdir -p emby/config emby/movies emby/tv emby/music
   ```

2. Copia tu contenido multimedia a las carpetas correspondientes:
   - Películas → `emby/movies/`
   - Series → `emby/tv/`
   - Música → `emby/music/`

3. Levanta el contenedor:
   ```bash
   cd emby
   docker compose up -d
   ```

4. Accede a través del navegador en `http://IP_DEL_SERVIDOR:8096`

5. Completa la configuración inicial:
   - Crea tu usuario administrador
   - Añade las carpetas multimedia (`/data/movies`, `/data/tv`, `/data/music`)
   - Configura idioma y preferencias de metadatos
   - Opcional: configura la descarga de portadas y información

## 💡 Caso

Si Acceso externedominio fuera de tu red doméstica, usar HTTPS es fundamental por seguridad y privacidad. Nunca expongas la interfaz de administración directamente a Internet.
 
- Aquí es donde interviene un **Proxy Inverso** (como Nginx Proxy Manager, Traefik o Caddy). El proxy inverso actúa como un portero:
   - **Asegura la Conexión**: Maneja la obtención y renovación automática de certificados SSL/TLS (Let's Encrypt), cifrando todo el tráfico entre tu navegador y tu servidor Emby.
   - **Encaminamiento**: Redirige de forma inteligente el tráfico de tu dominio (`https://emby.tudominio.com`) al puerto interno de tu contenedor Emby, manteniendo el servidor oculto y seguro.

### Pasos Clave para el Acceso Exterior

1. **Configurar el Contenedor Emby**: Lanza Emby sin exponer sus puertos a Internet (solo al host o a la red Docker).
2. **Configurar el Proxy Inverso**: Crea una nueva entrada en tu Proxy Manager, apuntando tu subdominio (`emby.tudominio.com`) a la IP interna del contenedor Emby.
3. **Generar el Certificado**: El Proxy Manager se encargará de obtener el certificado HTTPS.

Con estos pasos, no solo tendrás un servidor multimedia funcional y organizado, sino que podrás acceder a él desde cualquier lugar con la confianza de que tu conexión está cifrada y segura.

### Configuración Caddyfile (ejemplo)
```caddy
emby.tudominio.com {
    reverse_proxy localhost:8096
    encode gzip
}
```

> **⚠️ Importante**: Asegúrate de que tu dominio apunte a la IP de tu servidor y que los puertos 80 y 443 estén abiertos para la validación de Let's Encrypt.

## 💡 Casos de uso

- **Cine en casa personal**: Transmite tu colección de películas y series a cualquier dispositivo en tu hogar o fuera de él.
- **Centro multimedia familiar**: Cada miembro de la familia tiene su propio perfil con recomendaciones personalizadas y controles parentales.
- **Acceso remoto seguro**: Disfruta de tu biblioteca multimedia mientras viajas o estás en la oficina, con conexión cifrada.
- **Integración con dispositivos DLNA**: Reproduce contenido directamente en televisores, consolas y otros dispositivos compatibles con DLNA.
- **Colección musical personal**: Accede a tu biblioteca de música desde cualquier dispositivo con calidad de sonido óptima.

## 🔒 Acceso remoto seguro (opcional)

Si deseas acceder a Emby desde fuera de tu red local de forma segura, puedes usar un proxy inverso como Caddy o Nginx para obtener un certificado gratuito de Let's Encrypt.

### Configuración Caddyfile (ejemplo)
```caddy
emby.tudominio.com {
    reverse_proxy localhost:8096
    encode gzip
}
```

### Acceso remoto seguro
1. Obtiene un dominio y apúntalo a tu servidor.
2. Instala Caddy o Nginx en tu servidor.
3. Configura el proxy inverso para apuntar a `localhost:8096`.
4. Obtén un certificado SSL (Caddy lo hace automáticamente, Nginx requiere Certbot).
5. Accede a través de `https://tudominio.com`.

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar servicios
```bash
docker compose restart
```

### Ver estado de salud
```bash
docker compose ps
```

### Limpiar y comenzar desde cero
```bash
docker compose down -v  # Elimina contenedores, redes y volúmenes
# Luego elimina la carpeta ./emby si quieres comenzar completamente limpio
```

## 📝 Licencia

Este proyecto se basa en [Emby](https://github.com/MediaBrowser/Emby) que está licenciado bajo la [GPLv2 License](https://github.com/MediaBrowser/Emby/blob/master/LICENSE.txt). La configuración y documentación proporcionada aquí está bajo la [MIT License](https://github.com/JLalib/emby-docker/blob/main/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [Emby y Docker: Cómo Montar tu Servidor Multimedia y Asegurar el Acceso con HTTPS](https://genbyte.blogspot.com/2025/10/emby-y-docker-como-montar-tu-servidor.html)
