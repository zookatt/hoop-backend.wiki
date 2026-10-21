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

