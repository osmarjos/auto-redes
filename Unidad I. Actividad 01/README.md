# Automatización de Infraestructura Digital
## Unidad I – Entornos de Desarrollo en la Automatización de Redes

---

| Campo            | Detalle                                           |
|------------------|---------------------------------------------------|
| **Institución**  | Universidad Tecnológica del Norte de Guanajuato|
| **Carrera**      | Ing. Redes Inteligentes y Ciberseguridad          |
| **Grupo**        | [GIRI6091-E]                                |
| **Unidad**       | Unidad I – Entornos de desarrollo en la automatización de redes |
| **Alumno**       | Jared Maxmiliano Balderas Domínguez                      |
| **Núm. Control** | [1223100800]                               |
| **Fecha**        | Lunes 01 de Junio del 2026                                         |

---

## Índice

1. [Introducción](#introducción)
2. [Desarrollo](#desarrollo)
   - [Descripción de Herramientas](#descripción-de-herramientas)
     - [Docker Engine](#docker-engine)
     - [Docker Compose](#docker-compose)
   - [Procedimiento de Instalación](#procedimiento-de-instalación)
     - [VSCode y Plugins](#vscode-y-plugins)
     - [Instalación de Docker](#instalación-de-docker)
     - [Instalación de Git](#instalación-de-git)
   - [Evidencia de Pruebas de Verificación](#evidencia-de-pruebas-de-verificación)
     - [Hello World en Docker](#hello-world-en-docker)
     - [Ejecución de archivo YML](#ejecución-de-archivo-yml)
3. [Actividad 2 – Configuración de la Aplicación](#actividad-2--configuración-de-la-aplicación)
   - [Archivo stack YML](#archivo-stack-yml)
   - [Dockerfile Backend](#dockerfile-backend)
   - [Dockerfile Frontend](#dockerfile-frontend)
4. [Conclusión](#conclusión)
5. [Bibliografía](#bibliografía)

---

## Introducción

El presente reporte documenta el proceso de instalación, configuración y verificación de un entorno de desarrollo orientado a la automatización de redes, correspondiente a la Unidad I de la materia **Automatización de Infraestructura Digital**. En el contexto actual, la infraestructura digital exige soluciones ágiles, reproducibles y escalables; es aquí donde la contenedorización y las herramientas de automatización juegan un papel fundamental.

A lo largo de este reporte se describen las herramientas principales utilizadas: **Docker Engine**, **Docker Compose** y **Docker Swagger**, cada una con un propósito específico dentro del ecosistema de automatización. Adicionalmente, se detallan los procedimientos de instalación de herramientas complementarias como **Visual Studio Code**, sus extensiones relevantes, **Git** como sistema de control de versiones, y la propia plataforma Docker.

El objetivo central de esta unidad es que el estudiante sea capaz de implementar un entorno de desarrollo funcional y reproducible que sirva como base para prácticas posteriores de automatización de redes. Para ello, se presentan evidencias visuales de las pruebas de funcionamiento realizadas, incluyendo la ejecución de la imagen `hello-world` de Docker y el despliegue de servicios mediante un archivo `.yml`. Finalmente, se incluye la configuración de una aplicación completa con servicios de base de datos (MySQL), administración web (PhpMyAdmin), y servicios de backend (Node.js) y frontend (Nginx), demostrando la integración de múltiples contenedores en un entorno de desarrollo profesional.

---

## Desarrollo

### Descripción de Herramientas

#### Docker Engine

Docker Engine es el motor principal de contenedorización. Se trata de una tecnología de código abierto que permite crear, administrar y ejecutar contenedores de manera aislada sobre el sistema operativo anfitrión. A diferencia de una máquina virtual, Docker comparte el kernel del sistema operativo, lo que lo hace significativamente más ligero y eficiente en el uso de recursos.

Sus componentes principales son:
- **dockerd** – El daemon que escucha las solicitudes de la API de Docker y gestiona los objetos Docker.
- **Docker CLI** – La interfaz de línea de comandos utilizada para interactuar con el daemon.
- **Docker API REST** – La interfaz de programación que permite a las herramientas externas comunicarse con Docker.

```bash
# Verificar la versión instalada de Docker Engine
docker --version
# docker --version 
#Docker version 26.1.3, build 26.1.3-0ubuntu1~20.04.1
# Ver información general del sistema Docker
docker info
```

#### Docker Compose

Docker Compose es una herramienta que permite definir y ejecutar aplicaciones multi-contenedor. Utiliza un archivo de configuración en formato YAML (`docker-compose.yml`) donde se especifican los servicios, redes y volúmenes que conforman la aplicación. Con un solo comando se puede levantar o detener toda la infraestructura definida.

Sus características principales incluyen:
- Definición declarativa de servicios en un único archivo.
- Gestión automática de redes internas entre contenedores.
- Soporte para variables de entorno, volúmenes persistentes y dependencias entre servicios.

```bash
# Levantar todos los servicios definidos en el archivo YML
docker compose up -d

# Detener y eliminar los contenedores
docker compose down

# Ver el estado de los servicios
docker compose ps

# Ver logs de un servicio específico
docker compose logs nombre-servicio
```

---

### Procedimiento de Instalación

#### VSCode y Plugins

Visual Studio Code es el editor de código fuente utilizado como entorno de desarrollo integrado (IDE). Su ecosistema de extensiones permite adaptarlo a cualquier flujo de trabajo.

**Instalación en Ubuntu/Debian:**

```bash
# Descargar el paquete .deb desde la página oficial
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /etc/apt/trusted.gpg.d/
echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/trusted.gpg.d/packages.microsoft.gpg] \
  https://packages.microsoft.com/repos/code stable main" | \
  sudo tee /etc/apt/sources.list.d/vscode.list
sudo apt update
sudo apt install code -y
```

**Extensiones recomendadas para automatización de redes:**

| Extensión                      | Identificador                        | Propósito                              |
|-------------------------------|--------------------------------------|----------------------------------------|
| Docker                        | `ms-azuretools.vscode-docker`        | Gestión de contenedores desde VSCode   |
| YAML                          | `redhat.vscode-yaml`                 | Validación y autocompletado de YML     |
| Remote - Containers           | `ms-vscode-remote.remote-containers` | Desarrollo dentro de contenedores      |
| GitLens                       | `eamodio.gitlens`                    | Historial y anotaciones de Git         |
| REST Client                   | `humao.rest-client`                  | Pruebas de APIs REST                   |

```bash
# Instalar extensiones desde la terminal
code --install-extension ms-azuretools.vscode-docker
code --install-extension redhat.vscode-yaml
code --install-extension ms-vscode-remote.remote-containers
code --install-extension eamodio.gitlens
```

#### Instalación de Docker

**Requisitos previos (Ubuntu 22.04 / Debian):**

```bash
# Actualizar índice de paquetes
sudo apt-get update

# Instalar dependencias necesarias
sudo apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# Agregar la clave GPG oficial de Docker
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Agregar el repositorio de Docker
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalar Docker Engine, CLI, containerd y Docker Compose
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

# Agregar el usuario actual al grupo docker (evitar usar sudo)
sudo usermod -aG docker $USER
newgrp docker

# Habilitar Docker al inicio del sistema
sudo systemctl enable docker
sudo systemctl start docker
```

**Verificación:**

```bash
docker --version
#Docker version 26.1.3, build 26.1.3-0ubuntu1~20.04.1

docker compose version
# docker compose version
#Docker Compose version v2.35.1

```

#### Instalación de Git

```bash
# Instalar Git
sudo apt-get install -y git

# Configurar identidad del usuario
git config --global user.name "jared maximiliano balderas dominguez"
git config --global user.email "jaredbalderas17@gmail.com"

# Verificar instalación
git --version
# git version 2.25.1

```

**Inicializar un repositorio y conectarlo a GitHub:**

```bash
# Inicializar repositorio local
git init

# Agregar todos los archivos
git add .

# Realizar el primer commit
git commit -m "feat: configuración inicial del entorno de automatización"

# Conectar con repositorio remoto en GitHub
git remote add origin https://github.com/usuario/automatizacion-redes.git

# Subir cambios
git push -u origin main
```

---

### Evidencia de Pruebas de Verificación

#### Hello World en Docker

La imagen `hello-world` es la prueba estándar para verificar que Docker Engine fue instalado correctamente y que el daemon está en ejecución.

```bash
docker run hello-world
```
![image](img/image.png)

**Salida esperada:**

```
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.
```

> ✅ **Resultado:** La ejecución exitosa de `hello-world` confirma que Docker Engine está operacional, el daemon responde correctamente, y la comunicación con Docker Hub funciona.

#### Ejecución de archivo YML

Para verificar el funcionamiento de Docker Compose, se ejecuta un archivo `.yml` de prueba que levanta un servicio sencillo:

```bash
# Levantar los servicios definidos en el archivo YML
docker compose -f stack-jmbd.yml up -d

# Verificar que los contenedores están corriendo
docker compose -f stack-jmbd.yml ps

# Ver los logs de todos los servicios
docker compose -f stack-jmbd.yml logs
```

**Lista de verificación del entorno de desarrollo:**

| Componente           | Comando de verificación           | Estado esperado |
|----------------------|-----------------------------------|-----------------|
| Docker Engine        | `docker --version`                |  Instalado    |
| Docker Compose       | `docker compose version`          |  Instalado    |
| Git                  | `git --version`                   |  Instalado    |
| VSCode               | `code --version`                  |  Instalado    |
| Hello World          | `docker run hello-world`          |  Ejecutado    |
| Contenedor YML       | `docker compose up -d`            |  Operacional  |
| Acceso PhpMyAdmin    | `http://localhost:9090`           |  Accesible    |
| Acceso Backend       | `http://localhost:8080`           |  Accesible    |
| Acceso Frontend      | `http://localhost`                |  Accesible    |

---


## Conclusión


El desarrollo de esta primera unidad permitió adquirir los conocimientos y habilidades fundamentales para implementar un entorno de desarrollo completo orientado a la automatización de infraestructura digital. A través de la instalación y configuración de herramientas como Docker Engine, Docker Compose, Visual Studio Code y Git, fue posible comprender la arquitectura de la contenedorización y su relevancia en los entornos modernos de desarrollo de software y redes.

Uno de los hallazgos más importantes fue constatar cómo Docker Compose simplifica drásticamente la gestión de aplicaciones multi-contenedor: lo que anteriormente requería la configuración manual de múltiples servidores, redes y dependencias puede ahora definirse de forma declarativa en un único archivo YAML y desplegarse con un solo comando. Esto tiene implicaciones directas en la reproducibilidad de los entornos, la eliminación de inconsistencias entre desarrollo y producción, y la escalabilidad de las aplicaciones.

La implementación de la aplicación "Sistema de Ventas" demostró en la práctica la integración de cuatro servicios independientes (MySQL, PhpMyAdmin, Backend Node.js y Frontend Nginx) que se comunican entre sí a través de una red interna gestionada por Docker, con persistencia de datos asegurada mediante volúmenes nombrados. Esta arquitectura constituye la base sobre la cual se construyen sistemas más complejos de automatización de redes en entornos reales de producción.

---

## Bibliografía

Bell, P. (2014). *Introducing GitHub: A non-technical guide*. O'Reilly Media.

Docker, Inc. (2024). *Docker documentation: Get started*. https://docs.docker.com/get-started/

Gift, N., Behrman, K., Deza, A., & Gheorghiu, G. (2019). *Python for DevOps: Learn ruthlessly effective automation*. O'Reilly Media.

Hillar, G. C. (2016). *Building RESTful Python web services*. Packt Publishing.

Jackson, C., Paquin, J., & Calabrese, C. (2020). *Cisco certified DevNet associate DEVASC 200-901 official cert guide*. Cisco Press.

Lenz, M. (2018). *Python continuous integration and delivery: A concise guide with examples*. Apress.

Tsitoara, M. (2019). *Beginning Git and GitHub: A comprehensive guide to version control, project management, and teamwork for the new developer*. Apress.

---

## Anexo – Recursos de la Comunidad de Colaboración

| Recurso                        | URL                                               | Propósito                                |
|-------------------------------|---------------------------------------------------|------------------------------------------|
| Repositorio del Profesor       | https://github.com/edomenzain/automatizacion-redes | Recursos base del curso                 |
| Docker Hub                    | https://hub.docker.com/                           | Repositorio oficial de imágenes Docker  |
| Docker Documentation          | https://docs.docker.com/                          | Documentación oficial de Docker         |
| Play with Docker              | https://labs.play-with-docker.com/                | Sandbox online para practicar Docker    |
| Stack Overflow – Docker        | https://stackoverflow.com/questions/tagged/docker | Comunidad de soporte técnico            |
| GitHub Community              | https://github.com/community                      | Foros y discusiones de la comunidad     |
| Node.js Documentation         | https://nodejs.org/en/docs/                       | Referencia oficial de Node.js           |
| Nginx Documentation           | https://nginx.org/en/docs/                        | Referencia oficial de Nginx             |
