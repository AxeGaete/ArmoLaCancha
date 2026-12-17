# Publicar ArmoLaCancha en Render (Docker)

## 1. Preparar GitHub
- Asegurate de que `.env` no se suba. Este repositorio incluye `.env.example` con valores ficticios.
- Si alguna credencial real estuvo en un commit público, cambiala/revócala. Quitar el archivo del último commit no borra el historial; para limpiar el historial se requiere reescribirlo.
- Subí `DockerfileRender` a la rama que vas a desplegar.

## 2. Base MySQL
Render ofrece PostgreSQL administrado, pero esta aplicación está configurada para MySQL. Usá un proveedor externo que ofrezca MySQL accesible desde internet. Creá una base y guardá host, puerto, nombre, usuario y contraseña.

## 3. Crear Web Service
- En Render: New + > Web Service.
- Conectá el repositorio de GitHub.
- Elegí Runtime/Environment: Docker.
- En Dockerfile Path indicá `DockerfileRender`.
- Deploy.

## 4. Variables de entorno en Render
Agregá en Environment, como variables individuales:
- `DB_HOST`: host MySQL del proveedor
- `DB_PORT`: puerto (usualmente `3306`)
- `DB_NAME`: nombre de la base
- `DB_USER`: usuario MySQL
- `DB_PASSWORD`: contraseña MySQL
- `MAIL_USERNAME`: usuario de correo, si la funcionalidad de email se usa
- `MAIL_PASSWORD`: contraseña o app-password de correo, si corresponde

No configures las variables `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER` ni `MYSQL_PASSWORD` en el Web Service; son variables del contenedor de MySQL local de Docker Compose, no las lee la app.

## 5. Notas
- El contenedor compila el WAR con Maven/Java 25 y lo sirve en Jetty 12.
- Jetty toma el puerto de la variable `PORT` que Render define; localmente usa 8080.
- Hibernate tiene `hbm2ddl.auto=update` y `data.sql` carga datos de prueba al iniciar. Revisá el seed antes de usar datos reales.
- El ZIP preparado no contiene el `.env` original ni el log `replay_pid`.
