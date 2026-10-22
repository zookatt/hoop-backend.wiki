# Desplegue de la aplicacion HOOP

Consiste en tres fases:
* FASE 1 - Deplegue de base de datos
* FASE 2 - Deplegue de backend
* FASE 2 - Deplegue de frontend

## FASE 1
## Deplegue de base de datos MySQL en Aiven

Aiven hospeda la base de datos MySQL de HOOP. El backend Spring Boot debe ejecutarse localmente o desplegarse en otro servicio.

## 1. Crear la base de datos

1. Crear un servicio **Aiven for MySQL**.
2. Crear la base de datos `mysql-8c1a10f`.
3. Copiar desde **Connection information** el host, puerto, usuario y password.

## 2. Configurar el backend

Crear un archivo `.env` en la raiz de `hoop-backend`:

```text
SPRING_PROFILES_ACTIVE=dev
DB_URL=jdbc:mysql://<host-aiven>:<puerto>/hoop?sslMode=REQUIRED
DB_USERNAME=<usuario-aiven>
DB_PASSWORD=<password-aiven>
JWT_KEY=<clave-base64-de-88-caracteres>
SPRING_DOCKER_COMPOSE_ENABLED=false
```

Las variables `MYSQL_*` solo se utilizan con Docker local. No se deben subir secretos ni el archivo `.env` a GitHub.

## 3. Ejecutar y comprobar

La configuracion `HoopBackendApplication` de VS Code carga el archivo `.env`. Al arrancar deben aparecer estos mensajes:

```text
HikariPool-1 - Start completed
Tomcat started on port 8080
Started HoopBackendApplication
```

Comprobar el login mediante Basic Auth:

```text
POST http://localhost:8080/api/v1/auth/token
```

Las peticiones protegidas deben enviar:

```text
Authorization: Bearer <token>
```

La password de Aiven pertenece a la conexion de la base de datos. Las passwords de los usuarios de HOOP se almacenan cifradas con BCrypt en `user_credentials`.


Aiven hospeda la base de datos MySQL de HOOP. El backend Spring Boot debe ejecutarse localmente o desplegarse en otro servicio.

## 1. Crear la base de datos

1. Crear un servicio **Aiven for MySQL**.
2. Crear la base de datos `mysql-8c1a10f`.
3. Copiar desde **Connection information** el host, puerto, usuario y password.

## 2. Configurar el backend

Crear un archivo `.env` en la raiz de `hoop-backend`:

```text
SPRING_PROFILES_ACTIVE=dev
DB_URL=jdbc:mysql://<host-aiven>:<puerto>/hoop?sslMode=REQUIRED
DB_USERNAME=<usuario-aiven>
DB_PASSWORD=<password-aiven>
JWT_KEY=<clave-base64-de-88-caracteres>
SPRING_DOCKER_COMPOSE_ENABLED=false
```

Las variables `MYSQL_*` solo se utilizan con Docker local. No se deben subir secretos ni el archivo `.env` a GitHub.

## 3. Ejecutar y comprobar

La configuracion `HoopBackendApplication` de VS Code carga el archivo `.env`. Al arrancar deben aparecer estos mensajes:

```text
HikariPool-1 - Start completed
Tomcat started on port 8080
Started HoopBackendApplication
```

Comprobar el login mediante Basic Auth:

```text
POST http://localhost:8080/api/v1/auth/token
```

Las peticiones protegidas deben enviar:

```text
Authorization: Bearer <token>
```

La password de Aiven pertenece a la conexion de la base de datos. Las passwords de los usuarios de HOOP se almacenan cifradas con BCrypt en `user_credentials`.

## FASE 2
## Despliegue del backend en Render

El backend se despliega como un Web Service Docker en Render y utiliza la base de datos MySQL alojada en Aiven.

## Preparacion

La configuracion comun acepta el puerto asignado por el proveedor:

```properties
server.port=${PORT:8080}
```

El perfil `prod` utiliza variables de entorno y desactiva Docker Compose:

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
spring.docker.compose.enabled=false
```

Antes de subir los cambios se puede comprobar la imagen localmente:

```powershell
docker build -t hoop-backend .
```
## CORS en Backend

En SegurityConfig.java anadir la ruta de vercel para permitir hacer peticiones

```
config.setAllowedOrigins(List.of(
        "http://localhost:5173",
        "https://hoop-frontend.vercel.app"));
```

## Configuracion en Render

1. Crear un **Web Service** conectado al repositorio de GitHub.
2. Seleccionar la rama `main`, el lenguaje `Docker` y el plan `Free`.
3. Mantener `./Dockerfile` como ruta del Dockerfile.
4. Configurar `/api-docs` como Health Check Path.
5. Agregar las variables de entorno:

```text
SPRING_PROFILES_ACTIVE=prod
DB_URL=jdbc:mysql://HOST_AIVEN:PUERTO/hoop?sslMode=REQUIRED
DB_USERNAME=USUARIO_AIVEN
DB_PASSWORD=CONTRASENA_AIVEN
JWT_KEY=CLAVE_JWT_DE_PRODUCCION
SPRING_DOCKER_COMPOSE_ENABLED=false
CORS_ALLOWED_ORIGINS=http://localhost:5173,https://hoop-frontend.vercel.app
```

`PORT` no se configura manualmente porque Render lo proporciona. Las variables `MYSQL_*` solo se utilizan para el contenedor MySQL local y tampoco se necesitan en Render.

## Publicacion y comprobacion

Cada `push` a `main` inicia un nuevo despliegue:

```powershell
git push origin main
```

Una vez finalizado, se comprueba la API con las rutas publicas:

```text
https://<URL_RENDER>/api-docs
https://<URL_RENDER>/swagger-ui.html
```

El login se prueba con Basic Auth mediante:

```http
POST https://<URL_RENDER>/api/v1/auth/token
```

Los secretos se guardan exclusivamente en Render. El archivo `.env` permanece ignorado por Git y se utiliza solo en desarrollo local.

## FASE 3
## Despliegue del frontend en Vercel

El frontend de HOOP se publica en Vercel y consume el backend desplegado en Render:

```text
https://hoop-backend-8a1z.onrender.com
```

## Preparacion

Comprobar que la aplicacion compila antes de publicar:

```powershell
npm install
npm run build
```

El archivo `vercel.json` contiene dos redirecciones:

- `/api/*` se envia al backend de Render.
- El resto de rutas se dirige a `index.html` para que Vue Router pueda abrir y recargar rutas internas.

Como el frontend utiliza `/api/v1` como ruta relativa, no necesita una variable `VITE_API_URL` en Vercel.

## Configuracion en Vercel

1. Subir `vercel.json` y el resto de cambios al repositorio de GitHub.
2. En Vercel, seleccionar **Add New > Project** e importar el repositorio `hoop-frontend`.
3. Usar **Vite** como Framework Preset.
4. Mantener estos valores:

```text
Build Command: npm run build
Output Directory: dist
Install Command: npm install
```

5. No agregar secretos ni variables de base de datos al frontend.
6. Pulsar **Deploy** y guardar la URL final, por ejemplo:

```text
https://hoop-frontend.vercel.app
```

## Comprobacion

1. Abrir la URL de Vercel.
2. Recargar una ruta interna para comprobar la redireccion de Vue Router.
3. Iniciar sesion con un usuario valido.
4. Comprobar en las herramientas del navegador que `POST /api/v1/auth/token` responde correctamente.
5. Consultar, crear y modificar una incidencia segun los permisos del usuario.

En el plan gratuito, la primera peticion puede tardar mientras Render reactiva el backend.

