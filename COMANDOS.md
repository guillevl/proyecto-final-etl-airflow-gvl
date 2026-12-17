# Comandos y resultados

En este documento recojo los principales comandos utilizados durante el desarrollo de la práctica, el objetivo de cada uno y los resultados obtenidos.

## 1. Preparación y comprobación del entorno

| Fase | Comando o acción | Qué quería comprobar | Resultado observado |
|---|---|---|---|
| Sistema operativo | `cat /etc/os-release` | Identificar el sistema operativo utilizado. | Ubuntu 26.04 LTS sobre WSL. |
| Docker | `docker --version` | Comprobar la instalación de Docker. | Versión 29.10.2. |
| Docker Compose | `docker compose version` | Comprobar la disponibilidad de Docker Compose. | Versión v5.8.1. |
| Motor Docker | `docker ps` | Verificar la comunicación con el motor de Docker. | El comando se ejecutó correctamente, sin contenedores activos inicialmente. |
| Git | `git --version` | Comprobar la disponibilidad del sistema de control de versiones. | Versión 2.53.0. |
| Kubernetes | `kubectl version --client` | Comprobar la instalación del cliente de Kubernetes. | Versión v1.36.1. |
| Minikube | `minikube version` | Verificar la instalación de Minikube. | Versión v1.39.0. |
| Recursos | `free -h`, `df -h /` y `nproc` | Consultar la memoria, el almacenamiento y los procesadores disponibles. | 5,8 GiB de RAM total, 954 GB de espacio disponible y 4 procesadores lógicos. |
| Clúster local | `minikube start -p master-airflow --driver=docker --cpus=2 --memory=3072` | Iniciar un clúster local de Kubernetes utilizando Docker. | Clúster iniciado con Kubernetes v1.37.0. |
| Estado del clúster | `minikube status -p master-airflow` | Comprobar el estado de los componentes principales. | Host, kubelet y API Server en estado Running y kubeconfig configurado. |
| Comprobación del nodo | `kubectl --context=master-airflow get nodes` | Verificar la disponibilidad del nodo. | Nodo master-airflow en estado Ready. |
| Componentes internos | `kubectl --context=master-airflow get pods -A` | Comprobar el funcionamiento de los componentes de Kubernetes. | Los ocho pods del sistema estaban en estado Running, sin reinicios. |

## 2. Preparación del repositorio

| Fase | Comando o acción | Qué quería comprobar | Resultado observado |
|---|---|---|---|
| Descarga del material | `git clone https://github.com/daniel-errebe/contenedores_virtualizacion_master.git material-profesor` | Obtener el material original de la asignatura. | Repositorio clonado correctamente. |
| Revisión del proyecto | `ls -la material-profesor/evaluacion_final/proyecto-airflow` | Identificar los archivos proporcionados y comprobar la existencia de archivos ocultos. | Se identificaron los archivos de configuración, código, documentación y evidencias. |
| Directorio de trabajo | `mkdir proyecto-final-etl-airflow-gvl` | Crear un directorio independiente para la entrega. | Directorio creado correctamente. |
| Copia del proyecto | `cp -a material-profesor/evaluacion_final/proyecto-airflow/. proyecto-final-etl-airflow-gvl/` | Copiar el proyecto inicial incluyendo los archivos ocultos. | Se copió el contenido completo del proyecto sin modificar el repositorio original. |
| Directorio del proyecto | `cd proyecto-final-etl-airflow-gvl` | Acceder al directorio de trabajo. | Acceso correcto a la raíz del proyecto. |
| Inicialización de Git | `git init -b main` | Crear un repositorio local independiente. | Repositorio inicializado con main como rama principal. |
| Editor de código | `code .` | Abrir el proyecto en Visual Studio Code. | Proyecto abierto mediante la integración con WSL. |
| Variables de entorno | `cp .env.example .env` | Crear el archivo de configuración local. | Archivo creado y contraseña de prueba configurada. |
| Exclusión de credenciales | `git check-ignore -v .env` | Verificar que Git ignora el archivo de configuración local. | Se confirmó que la primera regla de .gitignore excluye .env. |
| Archivos ignorados | `git status --short --ignored` | Comprobar qué archivos quedan fuera del control de versiones. | El archivo .env apareció marcado con !! y .env.example quedó disponible para su seguimiento. |
| Repositorio remoto | `git remote add origin https://github.com/guillevl/proyecto-final-etl-airflow-gvl.git` | Vincular el repositorio local con GitHub. | Repositorio remoto configurado con el nombre origin. |
| Verificación del remoto | `git remote -v` | Comprobar las direcciones de descarga y subida. | Ambas direcciones apuntaban al repositorio de la entrega. |
| Preparación del commit | `git add .` | Incorporar los archivos del proyecto al área de preparación. | Archivos preparados respetando las exclusiones de .gitignore. |
| Primer commit | `git commit -m "Inicializar proyecto ETL con Airflow y PostgreSQL a partir del material proporcionado"` | Registrar el estado inicial del proyecto. | Primer commit creado con identificador 7857867. |
| Publicación | `git push -u origin main` | Publicar el proyecto en GitHub. | Repositorio publicado y rama main sincronizada con origin/main. |
| Verificación final | `git status`, `git log --oneline` y `git branch -vv` | Comprobar el historial y la sincronización del repositorio. | Rama local actualizada y sin cambios pendientes. |

### Evidencias

- [Comprobación de la exclusión del archivo .env](evidencias/01-verificacion-gitignore.png)