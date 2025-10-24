# Práctica: Servidor de Base de Datos PostgreSQL con Docker

## 1. Título
Implementación de contenedores PostgreSQL en Docker y análisis de persistencia de datos con y sin volúmenes.

## 2. Tiempo de duración
120 minutos

## 3. Fundamentos

En esta práctica se exploran los conceptos de virtualización ligera mediante contenedores y la gestión de bases de datos PostgreSQL dentro de ellos. Docker permite crear entornos aislados y reproducibles llamados contenedores, los cuales contienen todos los servicios y dependencias necesarias para ejecutar aplicaciones sin interferir con el sistema operativo del host.

PostgreSQL es un sistema de gestión de bases de datos relacional (RDBMS) robusto y ampliamente usado, que soporta transacciones ACID y SQL estándar. En esta práctica se demuestra cómo los datos se comportan dependiendo de si se utiliza un volumen persistente o no.

Un volumen en Docker es un espacio de almacenamiento independiente del ciclo de vida del contenedor. Si un contenedor se elimina, los datos almacenados en el volumen permanecen, permitiendo la persistencia de información crítica como bases de datos. Por el contrario, los datos almacenados directamente dentro del contenedor se eliminan al destruirlo.

La práctica abarca la creación de usuarios, bases de datos y tablas desde el CLI de PostgreSQL, la conexión mediante psql, y la comprobación de la persistencia de datos.

## 4. Conocimientos previos

Para realizar esta práctica, el estudiante debe tener claros los siguientes conceptos:  

- Comandos básicos de Docker (`run`, `exec`, `stop`, `rm`, `volume`).  
- Manejo de la terminal o CMD en Windows/Linux.  
- Conexión y manipulación de bases de datos PostgreSQL mediante `psql`.  
- Conceptos de volúmenes y persistencia de datos en Docker.  
- Conceptos básicos de SQL: creación de tablas, inserción y consulta de datos.


## 5. Objetivos a alcanzar

- Implementar contenedores con PostgreSQL en Docker.  
- Comprender la diferencia entre almacenar datos dentro de un contenedor vs en un volumen.  
- Manipular bases de datos y tablas mediante comandos SQL.  
- Verificar la persistencia de datos usando volúmenes de Docker.

## 6. Equipo necesario

- Computador con sistema operativo **Windows/Linux/MacOS**.  
- Docker Desktop o Docker Engine instalado (versión 20.10 o superior).  
- Conexión a internet para descargar imágenes Docker.  
- Acceso a terminal o CMD para ejecutar comandos Docker y PostgreSQL.

## 7. Material de apoyo

- Documentación oficial de Docker: [https://docs.docker.com/](https://docs.docker.com/)  
- Documentación oficial de PostgreSQL: [https://www.postgresql.org/docs/](https://www.postgresql.org/docs/)  
- Guías de la asignatura sobre contenedores y bases de datos.  
- Cheatsheet Linux para manejo de la terminal.

## 8. Procedimiento

**Paso 1:** 
- Crear un contenedor PostgreSQL con el nombre server_db1.
- Conectar un administrador de base de datos (como DataGrip, TablePlus o cualquier otro) al contenedor server_db1.
- Crear una base de datos llamada test.
- En la base de datos test, crear una tabla llamada customer con los campos: id, fullname y status.

**Figura 1-1.** Pasos 1-4
![Pasos 1-4](evidencias/parte1-1.png)

**Paso 2:** 
- Insertar al menos un registro en la tabla customer.
- Detener y eliminar el contenedor server_db1.
- Volver a crear el contenedor PostgreSQL con el mismo nombre server_db1.
- Conectarse nuevamente desde el administrador de base de datos.
- Verificar que la base de datos test ya no existe, demostrando que los datos no se han conservado

**Figura 1-2.** Pasos 5- 9
![Pasos 5-9](evidencias/parte1-2.png)

**Paso 3:** 
- Crear un volumen en Docker con el comando:
- Crear un contenedor PostgreSQL con el nombre server_db2, asociando el volumen creado:
- Conectarse al contenedor con DataGrip, TablePlus o cualquier otro
- Crear la base de datos test.
- Crear la tabla customer con los campos: id, fullname, status.

**Figura 1-3.** Parte 2/1
![Parte 2/1](evidencias/pasos2-1.png)

**Paso 4:** 

- Insertar al menos un registro en la tabla.
- Detener y eliminar el contenedor server_db2.
- Volver a crear el contenedor server_db2 usando el volumen pgdata nuevamente.
- Conectarse desde el administrador de base de datos y verificar que la base de datos test y los registros han persistido.

**Figura 1-4.** Parte 2/2
![Parte 2/2](evidencias/pasos2-2.png)

## 9. Resultados esperados

- **Parte 1: Base de datos sin volumen**
  - Al eliminar el contenedor `server_db1`, todos los datos se pierden.  
  - La base de datos `test` y la tabla `customer` ya no existen.  
  - Cualquier consulta hacia `test` mostrará error o que la base de datos no existe.

- **Parte 2: Base de datos con volumen**
  - Al usar el volumen `pgdata`, los datos persisten incluso después de eliminar el contenedor `server_db2`.  
  - La base de datos `test` y la tabla `customer` permanecen intactas.  
  - Las consultas `SELECT * FROM customer;` muestran los registros insertados previamente.

## 10. Bibliografia

- Docker, Inc. (2025). *Docker Documentation*. Recuperado de [https://docs.docker.com/](https://docs.docker.com/)  
- PostgreSQL Global Development Group. (2025). *PostgreSQL Documentation*. Recuperado de [https://www.postgresql.org/docs/](https://www.postgresql.org/docs/)  
- Negus, C. (2021). *Linux Bible* (10th ed.). Wiley.  
- Wolff, J. (2020). *Docker Deep Dive*. Independently published.