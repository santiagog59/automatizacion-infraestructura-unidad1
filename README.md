# Automatización de Infraestructura Digital — Unidad I

---

## Portada

| | |
|---|---|
| **Institución** | Universidad Tecnológica del Norte de Guanajuato |
| **Carrera** | Ing. Redes Inteligentes y Ciberseguridad |
| **Materia** | Automatización de Infraestructura Digital |
| **Unidad** | Unidad I — Entornos de Desarrollo en la Automatización de Redes |
| **Grupo** | GIRI6091-E |
| **Nombre** | Garcia Juarez Jose Santiago |
| **Núm. Control** | 1223100476 |
| **Fecha** | Junio 2026 |

---

## Introducción

El presente reporte documenta el proceso de instalación, configuración y verificación de un entorno de desarrollo orientado a la automatización de infraestructura de redes, desarrollado en el marco de la Unidad I de la materia Automatización de Infraestructura Digital.

Para llevar a cabo esta práctica se utilizó una máquina virtual con sistema operativo Ubuntu 22.04 LTS configurada dentro de VirtualBox, con adaptador de red en modo puente para permitir la comunicación entre la máquina virtual y el equipo host a través de la red local. La conexión al entorno de trabajo se realizó mediante protocolo SSH, lo que permitió administrar la máquina virtual completamente desde la terminal del host.

Las herramientas principales utilizadas fueron Docker Engine, Docker Compose y Git, complementadas con el editor de código Visual Studio Code y sus extensiones para el desarrollo con contenedores y archivos YAML. Docker permitió crear y gestionar contenedores de manera eficiente, aislando cada componente de la aplicación en su propio entorno sin interferir con el sistema operativo base.

El proyecto desplegado consiste en una aplicación web de Sistema de Ventas compuesta por cuatro servicios contenerizados: un frontend desarrollado en Angular y servido mediante Nginx, un backend desarrollado en Node.js con Express, una base de datos MySQL 8.0 y una interfaz de administración de base de datos mediante PhpMyAdmin. Cada uno de estos servicios fue definido y orquestado mediante un archivo docker-compose en formato YAML, lo que permitió levantar toda la infraestructura con un solo comando.

A lo largo del desarrollo de la práctica se identificaron y resolvieron problemáticas reales como la incompatibilidad del método de autenticación de MySQL 8.0 con librerías de Node.js, la configuración de IP dinámica del entorno y la integración correcta entre servicios. El resultado final es un entorno completamente funcional y reproducible en cualquier red mediante un script de automatización.

---

## Desarrollo

### Descripción de Herramientas

#### Docker Engine

Docker Engine es el motor principal de la plataforma Docker. Es un servicio que corre en segundo plano en el sistema operativo y se encarga de gestionar el ciclo de vida de los contenedores: crearlos, iniciarlos, detenerlos y eliminarlos. Docker Engine permite empaquetar aplicaciones con todas sus dependencias en unidades llamadas contenedores, garantizando que funcionen de la misma manera en cualquier entorno, independientemente de la configuración del sistema operativo host.

A diferencia de las máquinas virtuales, los contenedores comparten el kernel del sistema operativo host, lo que los hace mucho más ligeros, rápidos de iniciar y eficientes en el uso de recursos.

#### Docker Compose

Docker Compose es una herramienta que forma parte del ecosistema Docker y permite definir y ejecutar aplicaciones compuestas por múltiples contenedores. Mediante un archivo en formato YAML se describen todos los servicios que conforman la aplicación, sus imágenes, puertos, volúmenes, variables de entorno y dependencias entre ellos.

En lugar de ejecutar múltiples comandos `docker run` de forma independiente, Docker Compose permite levantar toda la infraestructura con un solo comando: `docker compose up`. En esta práctica se utilizó para orquestar los cuatro servicios: MySQL, PhpMyAdmin, backend Node.js y frontend Nginx.

#### PhpMyAdmin / Docker Hub

Docker Hub es el repositorio público oficial de imágenes Docker. Funciona como una tienda de aplicaciones para contenedores, donde se pueden descargar imágenes oficiales de bases de datos, servidores web, lenguajes de programación y herramientas de administración. En esta práctica se utilizaron las imágenes oficiales de `mysql:8.0` y `phpmyadmin:latest` directamente desde Docker Hub.

PhpMyAdmin es una herramienta web para administrar bases de datos MySQL de forma visual. Permite crear tablas, ejecutar consultas SQL, importar y exportar datos, y gestionar usuarios sin necesidad de usar la línea de comandos.

---

### Procedimiento de Instalación

#### Instalación técnica de herramientas necesarias (VSCode y Plugins)

Se instaló Visual Studio Code mediante el gestor de paquetes snap:

```bash
sudo snap install --classic code
```

Una vez instalado se verificó la versión con `code --version` y se instalaron los siguientes plugins desde el marketplace de VSCode:

- **Docker** (Microsoft): permite gestionar imágenes y contenedores directamente desde VSCode
- **YAML** (Red Hat): resalta la sintaxis de archivos `.yml` y valida la estructura
- **GitLens**: mejora la integración con Git mostrando historial de cambios
- **Remote - SSH**: permite conectarse a la VM y editar archivos remotamente desde VSCode

![Versiones instaladas](imagenes/versiones.png)

> En la imagen se pueden observar las versiones instaladas: Docker 29.6.0, Docker Compose v5.1.4, Git 2.34.1 y VSCode 1.124.0.

---

#### Instalación técnica de Docker

Se agregó el repositorio oficial de Docker y se instaló mediante los siguientes comandos:

```bash
# Instalar dependencias
sudo apt install -y ca-certificates curl gnupg lsb-release

# Agregar llave GPG oficial de Docker
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Agregar repositorio
echo \
  "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalar Docker Engine y Compose
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

# Agregar usuario al grupo docker
sudo usermod -aG docker $USER
newgrp docker
```

---

#### Instalación técnica de Git

```bash
sudo apt install -y git
git config --global user.name "Garcia Juarez Jose Santiago"
git config --global user.email "sg955230@gmail.com"
```

Se clonó el repositorio del proyecto:

```bash
git clone https://github.com/edomenzain/automatizacion-redes
cd automatizacion-redes
```

---

### Evidencia de Verificación de Funcionamiento

#### Ejecución de imagen hello-world

Se ejecutó el comando `docker run hello-world` para verificar que Docker Engine está correctamente instalado y puede comunicarse con Docker Hub para descargar y ejecutar imágenes.

```bash
docker run hello-world
```

![Docker hello-world](imagenes/docker-hello-world.png)

> La imagen confirma que Docker pudo contactar al daemon, descargar la imagen desde Docker Hub y ejecutar el contenedor correctamente. El mensaje **"Hello from Docker!"** indica que la instalación es funcional.

---

#### Ejecución del archivo YML — Verificación de contenedores

Se creó el archivo `stack-GJJS.yml` con la definición de los cuatro servicios y se ejecutó con:

```bash
docker compose -f stack-GJJS.yml up -d --build
```

Se verificó que todos los contenedores están corriendo con:

```bash
docker ps
```

![Contenedores corriendo](imagenes/docker-ps.png)

> En la imagen se observan los 4 contenedores activos con estado **Up**:
> - `sistema-ventas-front` → puerto 80
> - `phpmyadmin` → puerto 9090
> - `sistema-ventas-back` → puerto 8080
> - `mysql-db` → puerto 3306

---

### Resultado Final

#### Frontend — Sistema de Ventas

Accesible en `http://192.168.1.94` con las credenciales:
- **Usuario:** admin
- **Contraseña:** 12345678

![Frontend Sistema de Ventas](imagenes/frontend.png)

> El frontend Angular es servido correctamente por el contenedor Nginx en el puerto 80. Se puede observar la interfaz del Sistema de Ventas con el usuario Eric Domenzain autenticado correctamente en la esquina superior derecha.

---

#### Backend — API REST

Accesible en `http://192.168.1.94:8080`

![Backend API](imagenes/backend.png)

> El backend Node.js responde correctamente en el puerto 8080. El mensaje **"API is located at /api"** confirma que el servidor Express está activo y conectado a la base de datos MySQL.

---

#### PhpMyAdmin — Base de Datos

Accesible en `http://192.168.1.94:9090`

![PhpMyAdmin](imagenes/phpmyadmin.png)

> PhpMyAdmin muestra la base de datos `sistema_ventas_db` correctamente importada con sus **8 tablas**: tbl_categoria, tbl_detalle_venta, tbl_imagen_producto, tbl_producto, tbl_rol, tbl_rol_usuario, tbl_usuario y tbl_venta. El servidor conectado es `mysql-db` corriendo MySQL 8.0.

---

## Conclusión

Garcia Juarez Jose Santiago

Durante el desarrollo de la Unidad I de Automatización de Infraestructura Digital se logró implementar exitosamente un entorno de desarrollo completo para la automatización de redes, utilizando tecnologías de contenedorización modernas como Docker Engine y Docker Compose.

A lo largo de la práctica se adquirió experiencia práctica en la configuración de máquinas virtuales con VirtualBox, el uso de protocolo SSH para administración remota, y la instalación y configuración de herramientas fundamentales como Docker, Git y Visual Studio Code. Se aprendió a construir imágenes Docker personalizadas mediante Dockerfiles, a definir infraestructuras multi-contenedor mediante archivos YAML, y a orquestar servicios interdependientes respetando el orden de inicio mediante la directiva `depends_on`.

Uno de los hallazgos más importantes fue la resolución de la incompatibilidad entre MySQL 8.0 y la librería `promise-mysql` de Node.js, causada por el cambio en el método de autenticación predeterminado de MySQL en su versión 8. Esta problemática se resolvió modificando el método de autenticación del usuario mediante el comando `ALTER USER`. Adicionalmente, se identificó y resolvió el problema de la IP dinámica del entorno, implementando un script de bash que detecta automáticamente la IP de la VM y actualiza la configuración del frontend antes de cada despliegue.

El resultado final es una aplicación web completa de Sistema de Ventas, compuesta por cuatro servicios contenerizados y completamente funcional, reproducible en cualquier red mediante un único comando de arranque.

---

## Bibliografía

Bell, P. (2015). *Introducing GitHub: A Non-technical Guide*. O'Reilly Media.

Docker Inc. (2024). *Docker Documentation*. https://docs.docker.com

Gift, N., Behrman, K., Deza, A., & Gheorghiu, G. (2019). *Python for DevOps:
   Learn Ruthlessly Effective Automation*. O'Reilly Media.

Hillar, G. C. (2016). *Building RESTful Python Web Services*. Packt Publishing.

Jackson, C., & Rowe, J. (2020). *Cisco Certified DevNet Associate DEVASC
   200-901 Official Cert Guide*. Cisco Press.

Lenz, M. (2018). *Python Continuous Integration and Delivery: A Concise Guide
   with Examples*. Apress.

MySQL AB. (2024). *MySQL 8.0 Reference Manual*. https://dev.mysql.com/doc/refman/8.0/en/

Nginx Inc. (2024). *Nginx Documentation*. https://nginx.org/en/docs/

Tsitoara, M. (2019). *Beginning Git and GitHub: A Comprehensive Guide to
   Version Control, Project Management, and Teamwork*. Apress.

---

## Recursos de la Comunidad

- Repositorio base del proyecto: https://github.com/edomenzain/automatizacion-redes
- Docker Hub — Imágenes oficiales utilizadas:
  - https://hub.docker.com/_/mysql
  - https://hub.docker.com/_/phpmyadmin
  - https://hub.docker.com/_/nginx
  - https://hub.docker.com/_/node
