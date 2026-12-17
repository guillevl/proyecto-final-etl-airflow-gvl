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

## 3. Validación y despliegue de Docker Compose

| Fase | Comando o acción | Qué quería comprobar | Resultado observado |
|---|---|---|---|
| Validación de Compose | `docker compose config -q` | Comprobar la validez de la configuración. | Código de salida 0. |
| Servicios | `docker compose config --services` | Identificar los servicios definidos. | Se identificaron los servicios postgres y airflow. |
| Volúmenes | `docker compose config --volumes` | Comprobar la definición del almacenamiento persistente. | Se identificó el volumen postgres_data. |
| Arranque | `docker compose up -d` | Crear y arrancar los servicios en segundo plano. | Se crearon la red, el volumen y los dos contenedores. |
| Estado | `docker compose ps` | Comprobar el funcionamiento de los contenedores. | Ambos contenedores estaban activos y PostgreSQL presentaba un estado healthy. |
| Logs PostgreSQL | `docker compose logs --tail=50 postgres` | Revisar la inicialización de PostgreSQL y la ejecución del script SQL. | Se ejecutó el script de inicialización y PostgreSQL quedó disponible para aceptar conexiones. |
| Logs Airflow | `docker compose logs --tail=50 airflow` | Comprobar la conexión con la base de metadatos. | Airflow creó correctamente sus tablas de metadatos. |
| Bases de datos | `docker compose exec postgres psql -U airflow -d airflow -c "SELECT datname FROM pg_database ORDER BY datname;"` | Comprobar las bases de datos disponibles. | Se confirmó la existencia de airflow y datos. |
| Tablas iniciales | `docker compose exec postgres psql -U airflow -d datos -c "\dt"` | Consultar las tablas existentes antes de ejecutar la ETL. | La base de datos datos todavía no contenía tablas. |
| Variables de conexión | `docker compose exec airflow printenv ETL_DB_HOST ETL_DB_PORT ETL_DB_NAME` | Identificar los parámetros de conexión utilizados por la ETL. | Se obtuvieron los valores localhost, 5432 y datos. |

### Evidencias

- [Validación de Docker Compose](evidencias/02-validacion-docker-compose.png)
- [Estado de los contenedores](evidencias/03-contenedores-activos.png)
- [Estado inicial de las bases de datos](evidencias/04-bases-datos-iniciales.png)

## 4. Primera ejecución del DAG y diagnóstico

| Fase | Comando o acción | Qué quería comprobar | Resultado observado |
|---|---|---|---|
| Acceso a Airflow | Acceso a http://localhost:8082 | Comprobar la disponibilidad de la interfaz web. | Interfaz accesible correctamente. |
| Identificación del DAG | Consulta del apartado Dags | Verificar que Airflow reconoce el flujo de trabajo. | DAG etl_productos disponible. |
| Ejecución manual | Activación del DAG mediante Trigger | Comprobar el funcionamiento completo de la ETL. | Las tareas extraer y transformar finalizaron correctamente, pero cargar falló. |
| Revisión de registros | Consulta de los logs de la tarea cargar | Identificar la causa del fallo. | Error de conexión rechazada al intentar acceder a localhost por el puerto 5432. |
| Análisis de configuración | Revisión de docker-compose.yml, .env.example y etl_productos.py | Identificar el origen del error de conexión. | Se detectó una configuración incorrecta de la variable ETL_DB_HOST. |

### Evidencias

- [DAG disponible en Airflow](evidencias/05-airflow-dag-inicial.png)
- [Ejecución fallida del DAG](evidencias/06-ejecucion-dag-fallida.png)
- [Registro del error de conexión](evidencias/07-error-conexion-postgresql.png)

## 5. Corrección del fallo y ejecución de la ETL

| Fase | Comando o acción | Qué quería comprobar | Resultado observado |
|---|---|---|---|
| Corrección de configuración | Modificación de `.env`, `.env.example` y `docker-compose.yml` | Corregir la dirección de conexión con PostgreSQL. | Se sustituyó localhost por postgres en la variable ETL_DB_HOST. |
| Revisión de cambios | `git diff` | Comprobar las modificaciones realizadas en los archivos versionados. | Se identificaron los cambios en .env.example y docker-compose.yml. |
| Validación | `docker compose config -q` | Verificar que la configuración corregida seguía siendo válida. | Código de salida 0. |
| Recreación del servicio | `docker compose up -d --force-recreate airflow` | Aplicar las nuevas variables de entorno. | Contenedor Airflow recreado correctamente. |
| Estado de los servicios | `docker compose ps` | Comprobar el funcionamiento de los contenedores. | Ambos servicios activos y PostgreSQL en estado healthy. |
| Variables de conexión | `docker compose exec airflow printenv ETL_DB_HOST ETL_DB_PORT ETL_DB_NAME` | Comprobar los parámetros de conexión corregidos. | Se obtuvieron los valores postgres, 5432 y datos. |
| Ejecución del DAG | Ejecución manual de etl_productos desde Airflow | Verificar la resolución del fallo. | Las tres tareas finalizaron correctamente. |

### Evidencias

- [Ejecución correcta del DAG](evidencias/08-ejecucion-dag-correcta.png)

## 6. Verificación de los resultados de la ETL

Para comprobar los datos almacenados en PostgreSQL ejecuté el siguiente comando:

```bash
docker compose exec postgres psql -U airflow -d datos \
  -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"
```

El objetivo era verificar que los nombres de los productos se habían normalizado correctamente y que los precios incluían el 21 % de IVA.

### Resultados obtenidos

| ID | Nombre | Precio original | Precio con IVA |
|---|---|---|---|
| 1 | TECLADO | 20,00 € | 24,20 € |
| 2 | RATON | 10,00 € | 12,10 € |
| 3 | PANTALLA | 100,00 € | 121,00 € |

La consulta devolvió tres registros. Comprobé que se habían eliminado los espacios sobrantes, que los nombres estaban en mayúsculas y que los precios se habían calculado correctamente.

### Evidencias

- [Consulta de los productos almacenados en PostgreSQL](evidencias/09-verificacion-datos-etl.png)

## 7. Segunda ejecución de la ETL

Siguiendo las indicaciones del ejercicio, ejecuté nuevamente el DAG `etl_productos` desde la interfaz de Airflow y repetí la consulta a PostgreSQL.

```bash
docker compose exec postgres psql -U airflow -d datos \
  -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"
```

### Resultados obtenidos

| Ejecución correcta | Registros insertados | Registros totales |
|---|---|---|
| Primera | 3 | 3 |
| Segunda | 3 | 6 |

Tras la segunda ejecución, comprobé que la tabla contenía seis registros. Los tres productos originales se habían insertado nuevamente con identificadores diferentes.

Este comportamiento se debe a que la tarea `cargar` utiliza una sentencia `INSERT` sin comprobar previamente si los productos ya existen en la tabla.

Por tanto, el proceso ETL no es idempotente, ya que cada ejecución con los mismos datos de entrada genera nuevos registros.

### Evidencias

- [Resultado de la segunda ejecución de la ETL](evidencias/10-segunda-ejecucion-etl.png)

## 8. Comprobación de la persistencia de datos

El objetivo de esta prueba era comprobar que los datos almacenados en PostgreSQL se conservaban después de eliminar y volver a crear los contenedores de Docker Compose.

Antes de realizar la prueba, la tabla `productos` contenía seis registros correspondientes a las dos ejecuciones correctas de la ETL.

| Fase | Comando o acción | Qué quería comprobar | Resultado observado |
|---|---|---|---|
| Detención de servicios | `docker compose down` | Eliminar los contenedores y la red conservando el volumen de PostgreSQL. | Se eliminaron ambos contenedores y la red del proyecto. |
| Reinicio de servicios | `docker compose up -d` | Recrear los servicios utilizando el volumen existente. | Los contenedores se iniciaron correctamente y PostgreSQL alcanzó el estado healthy. |
| Consulta de datos | Consulta SQL sobre la tabla productos | Comprobar si los datos seguían disponibles sin volver a ejecutar el DAG. | Se recuperaron los seis registros originales con los mismos identificadores, nombres y precios. |

Después del reinicio ejecuté la siguiente consulta:

```bash
docker compose exec postgres psql -U airflow -d datos \
  -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"
```

### Resultados obtenidos

| Comprobación | Antes del reinicio | Después del reinicio |
|---|---|---|
| Número de registros | 6 | 6 |
| Identificadores | 1 a 6 | 1 a 6 |
| Nombres de productos | Conservados | Conservados |
| Precios con IVA | Conservados | Conservados |

Los resultados confirmaron que los datos permanecían disponibles después de recrear los contenedores.

Esto se debe al volumen con nombre `postgres_data`, definido en el archivo `docker-compose.yml`, que permite conservar los datos de PostgreSQL independientemente del ciclo de vida del contenedor.

El comando `docker compose down` conserva este volumen. Para eliminar también los datos se utilizaría `docker compose down -v`, por lo que evité utilizar esta opción durante la prueba.

### Evidencias

- [Datos antes del reinicio](evidencias/10-segunda-ejecucion-etl.png)
- [Comprobación de persistencia después del reinicio](evidencias/11-persistencia-postgresql.png)

## 9. Construcción y verificación de la imagen Docker

Para este ejercicio completé el archivo `Dockerfile` proporcionado, utilizando la imagen oficial de Apache Airflow como base y añadiendo dos instrucciones `COPY` para incorporar el DAG y el archivo CSV.

| Fase | Comando o acción | Qué quería comprobar | Resultado observado |
|---|---|---|---|
| Detención de servicios | `docker compose down` | Detener los servicios de Docker Compose conservando los datos. | Se eliminaron los contenedores y la red del proyecto. |
| Preparación del Dockerfile | Incorporación de las dos instrucciones COPY | Incluir el DAG y el CSV dentro de la imagen. | Dockerfile completado utilizando la imagen oficial proporcionada. |
| Construcción | `docker build -t airflow-etl:1.0 .` | Construir una imagen personalizada de Airflow. | Imagen construida correctamente en 1,3 segundos. |
| Verificación | `docker run --rm --entrypoint ls airflow-etl:1.0 /opt/airflow/dags/etl_productos.py /opt/airflow/data/productos.csv` | Comprobar la existencia de ambos archivos dentro de la imagen sin montar carpetas externas. | Se localizaron correctamente los dos archivos. |

### Resultado de la comprobación

```text
/opt/airflow/dags/etl_productos.py
/opt/airflow/data/productos.csv
```

La comprobación confirmó que los archivos estaban incorporados directamente en la imagen. Para ello utilicé la opción `--entrypoint ls`, que permitió consultar su existencia sin iniciar Airflow.

La imagen quedó preparada para su posterior utilización en Kubernetes.

### Evidencias

- [Construcción y verificación de la imagen personalizada](evidencias/12-construccion-verificacion-imagen.png)

## 10. Despliegue de Airflow en Kubernetes

Para realizar este ejercicio utilicé Minikube con Docker como controlador y el perfil local `master-airflow`.

El objetivo era desplegar la imagen personalizada `airflow-etl:1.0` y comprobar que Airflow reconocía el DAG incorporado durante la construcción de la imagen.

| Fase | Comando o acción | Qué quería comprobar | Resultado observado |
|---|---|---|---|
| Revisión del manifiesto | `cat k8s/airflow-deployment.yaml` | Identificar la imagen, el número de réplicas y la configuración del Deployment. | Se identificó la imagen airflow-etl:1.0 y una réplica configurada. |
| Inicio de Minikube | `minikube start -p master-airflow --driver=docker` | Iniciar el clúster local de Kubernetes. | Clúster iniciado correctamente. |
| Comprobación del nodo | `kubectl --context=master-airflow get nodes` | Verificar la disponibilidad del nodo. | Nodo master-airflow en estado Ready. |
| Carga de la imagen | `minikube -p master-airflow image load airflow-etl:1.0` | Incorporar la imagen personalizada al entorno de Minikube. | Imagen cargada correctamente. |
| Creación del Deployment | `kubectl --context=master-airflow apply -f k8s/airflow-deployment.yaml` | Desplegar Airflow mediante el manifiesto proporcionado. | Deployment airflow-etl creado correctamente. |
| Seguimiento del despliegue | `kubectl --context=master-airflow rollout status deployment/airflow-etl --timeout=180s` | Esperar a que el despliegue estuviera disponible. | Despliegue completado satisfactoriamente. |
| Comprobación de réplicas | `kubectl --context=master-airflow get deployment airflow-etl` | Verificar que la réplica solicitada estaba disponible. | READY 1/1, UP-TO-DATE 1 y AVAILABLE 1. |
| Redirección de puertos | `kubectl --context=master-airflow port-forward deployment/airflow-etl 8083:8080` | Acceder a la interfaz de Airflow desde el navegador. | Redirección de puertos establecida correctamente. |
| Comprobación del DAG | Acceso a http://localhost:8083 | Verificar que Airflow reconoce el DAG incluido en la imagen. | DAG etl_productos disponible con las tareas extraer, transformar y cargar. |
| Cierre del port-forward | `Ctrl + C` | Finalizar la redirección de puertos. | Redirección finalizada. |
| Eliminación del Deployment | `kubectl --context=master-airflow delete -f k8s/airflow-deployment.yaml` | Retirar el Deployment creado durante la práctica. | Deployment eliminado correctamente. |
| Detención de Minikube | `minikube stop -p master-airflow` | Liberar los recursos utilizados por el clúster local. | Clúster detenido correctamente. |

### Resultado del despliegue

El Deployment alcanzó el estado esperado con una réplica disponible.

```text
NAME          READY   UP-TO-DATE   AVAILABLE   AGE
airflow-etl   1/1     1            1           29s
```

Accedí a la interfaz de Airflow mediante el puerto 8083 y comprobé que el DAG `etl_productos` estaba disponible.

Siguiendo las indicaciones del ejercicio, no ejecuté el DAG en Kubernetes, ya que este despliegue utiliza SQLite para los metadatos de Airflow y no incluye el servicio PostgreSQL necesario para realizar la carga de productos.

### Evidencias

- [Creación y verificación del Deployment en Kubernetes](evidencias/13-deployment-kubernetes.png)
- [DAG disponible en Airflow mediante port-forward](evidencias/14-airflow-kubernetes.png)