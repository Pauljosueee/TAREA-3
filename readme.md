# Práctica: Despliegue de una aplicación de inventario utilizando Docker Compose

## 1. Título
Despliegue de una aplicación de inventario utilizando Docker Compose

## 2. Tiempo de duración
45 minutos

## 3. Fundamentos

Docker es una plataforma que permite crear, desplegar y ejecutar aplicaciones dentro de contenedores, proporcionando un entorno aislado para cada aplicación. En esta práctica, se utilizó Docker para contenerizar tres componentes de un sistema de inventario: el frontend (Angular/Ionic), el backend (Node.js) y la base de datos (MariaDB). La comunicación entre estos contenedores se orquestó mediante Docker Compose, lo que facilita la gestión y despliegue conjunto de los servicios.

## 4. Conocimientos previos

Conocimiento básico de Docker y su uso para contenerizar aplicaciones.

Familiaridad con la creación de aplicaciones con Angular/Ionic y Node.js.

Manejo de bases de datos MariaDB y su configuración en contenedores Docker.

## 5. Objetivos a alcanzar

Objetivo general

Contenerizar una aplicación de inventario y desplegarla en un entorno Docker utilizando Docker Compose para orquestar los contenedores del frontend, backend y base de datos.

Objetivos específicos

Crear y contenerizar el backend utilizando Node.js.

Construir y contenerizar el frontend utilizando Angular/Ionic y servirlo con Nginx.

Configurar una base de datos MariaDB persistente mediante Docker.

Utilizar Docker Compose para gestionar y orquestar todos los contenedores de manera eficiente.

## 6. Equipo necesario

Computadora o laptop con sistema operativo compatible (Windows, macOS o Linux).

Docker Desktop instalado y funcionando correctamente.

Navegador web moderno (Chrome, Firefox, Edge, etc.) para acceder a la aplicación.

Conexión a Internet estable para descargar imágenes de Docker.

## 7. Material de apoyo

Documentación oficial de Docker: https://docs.docker.com

Documentación oficial de Angular/Ionic: https://angular.io/docs
, https://ionicframework.com/docs

Tutoriales y guías de instalación de Docker con Nginx y bases de datos MariaDB.

## 8. Procedimiento

**Paso 1:** Preparación de los Dockerfiles

Para contenerizar la aplicación, se crearon dos Dockerfiles para el frontend:

Dockerfile para el proceso de build del frontend: Este Dockerfile utiliza una imagen de Node.js para instalar las dependencias y ejecutar el build en modo producción.

**Figura 1-1.** 
![Paso 1](evidencias/paso1-1.png)

Dockerfile para servir los archivos estáticos con Nginx: Después del build, se utiliza Nginx para servir los archivos estáticos generados.

**Figura 1-2.** 
![Paso 1](evidencias/paso1-2.png)


**Paso 2:** 
Se creó un archivo docker-compose.yml para gestionar los contenedores del frontend, backend y la base de datos MariaDB.

**Figura 1-3.** 
![Paso 2](evidencias/paso2.png)

**Paso 3:** 
Para iniciar el sistema y construir las imágenes, se ejecutó el siguiente comando desde la raíz del proyecto:

**Figura 1-4.** 
![Paso 3](evidencias/paso3.png)

Este comando descarga las imágenes necesarias, construye las imágenes de los servicios definidos (frontend, backend, y mariadb), y las inicia.

**Paso 4:** 

Al finalizar la ejecución, se pudo acceder al frontend a través de http://localhost:80 y verificar que la aplicación de inventario se desplegó correctamente.

## 9. Resultados esperados

El frontend debe estar accesible en el puerto 80 de la máquina local.

El backend debe estar ejecutándose en el puerto 3000.

La base de datos debe estar configurada y accesible a través del puerto 3306.

La comunicación entre los contenedores de frontend, backend y base de datos debe ser correcta y sin errores.

## 10. Bibliografia

Docker Inc. (2025). Docker Documentation. Recuperado de https://docs.docker.com

Angular CLI (2025). Angular Documentation. Recuperado de https://angular.io/docs

Nginx Documentation. Recuperado de https://nginx.org/en/docs/

MariaDB Documentation. Recuperado de https://mariadb.org/documentation/