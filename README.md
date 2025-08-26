# Proyecto de Ejemplo: Conexión a PostgreSQL con Spring Boot

Este proyecto es una aplicación sencilla desarrollada con **Spring Boot** que muestra cómo conectarse a una base de datos **PostgreSQL**. Es ideal para aprender los conceptos básicos de integración entre Spring Boot y PostgreSQL.

---

## 🚀 Ejecución Rápida

### 1. Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd <NOMBRE_DEL_REPOSITORIO>
```

### 2. Crear la base de datos en PostgreSQL

Asegúrate de tener PostgreSQL instalado y en funcionamiento. Luego, crea una base de datos para el proyecto:

```sql
CREATE DATABASE nombre_de_tu_base_de_datos;
```

### 3. Configurar las credenciales

Edita el archivo `src/main/resources/application.properties` y coloca tus credenciales de PostgreSQL:

```
spring.datasource.url=jdbc:postgresql://localhost:5432/nombre_de_tu_base_de_datos
spring.datasource.username=TU_USUARIO
spring.datasource.password=TU_CONTRASEÑA
```

### 4. Ejecutar la aplicación

Desde la raíz del proyecto, ejecuta:

```bash
mvn spring-boot:run
```

La aplicación estará disponible en `http://localhost:8080`.

---

## 📂 Estructura del Proyecto

- `src/main/java/com/codelab/postgres/` — Código fuente principal
- `src/main/resources/` — Archivos de configuración
- `pom.xml` — Dependencias y configuración de Maven

---

## 📝 Notas

- Asegúrate de que el usuario de PostgreSQL tenga permisos para acceder y modificar la base de datos.
- Puedes usar herramientas como **pgAdmin** o la terminal para gestionar tu base de datos.
- Si necesitas cambiar el puerto o más configuraciones, edítalas en `application.properties`.

---

## Nota
También puedes usar **Docker** para levantar un contenedor de PostgreSQL rápidamente. Aquí tienes un comando básico:

```bash
docker run --name some-postgres -e POSTGRES_PASSWORD=TU_CONTRASEÑA -d -p 5432:5432 postgres
```
o también puedes alojar tu base de datos en la nube usando servicios como **ElephantSQL**.


¡Listo! Ahora puedes explorar y aprender cómo conectar Spring Boot con PostgreSQL de manera sencilla y práctica.

## Imagenes
![img.png](img%2Fimg.png)
Para crear un nuevo usuario
![img.png](img/img_1.png)
para consultarlo por su ID