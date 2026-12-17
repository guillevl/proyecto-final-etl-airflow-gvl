# Entrega final — ETL con Airflow y PostgreSQL

## Alumno y repositorio

- **Nombre:** Guillermo Vallejo López
- **Asignatura:** Contenedores y Virtualización
- **URL del repositorio:** [proyecto-final-etl-airflow-gvl](https://github.com/guillevl/proyecto-final-etl-airflow-gvl)

## Descripción del proyecto

El objetivo de esta práctica es implementar un proceso ETL (Extract, Transform, Load) mediante Apache Airflow y PostgreSQL, utilizando Docker Compose para gestionar los servicios necesarios.

El proceso parte de un archivo CSV que contiene información sobre productos y precios. Mediante un DAG de Airflow se realizan tres operaciones:

1. **Extracción:** lectura de los registros del archivo `data/productos.csv`.
2. **Transformación:** normalización de los nombres de los productos y cálculo del precio final aplicando un 21 % de IVA.
3. **Carga:** almacenamiento de los resultados en la tabla `productos` de la base de datos `datos` de PostgreSQL.

La práctica también incluye la construcción de una imagen personalizada de Airflow y su despliegue en un clúster local de Kubernetes mediante Minikube.

## Requisitos

Para el desarrollo de la práctica he utilizado un entorno Windows con Ubuntu mediante WSL y Docker Desktop.

Las herramientas y versiones utilizadas son las siguientes:

| Herramienta | Versión |
|---|---|
| Ubuntu | 26.04 LTS |
| Docker | 29.10.2 |
| Docker Compose | v5.8.1 |
| Git | 2.53.0 |
| Minikube | v1.39.0 |
| kubectl | v1.36.1 |
| Kubernetes | v1.37.0 |
| Visual Studio Code | 1.147.0 |

Apache Airflow y PostgreSQL se ejecutan mediante contenedores Docker, por lo que no es necesario instalarlos directamente en el sistema operativo.

Para las pruebas de Kubernetes he utilizado un perfil de Minikube denominado `master-airflow`, configurado con Docker como controlador, 2 CPU y 3072 MB de memoria.

## Estructura del proyecto

| Archivo o directorio | Descripción |
|---|---|
| `docker-compose.yml` | Configuración de los servicios de Airflow y PostgreSQL. |
| `.env.example` | Plantilla de las variables de entorno necesarias. |
| `.gitignore` | Exclusión de archivos locales y credenciales del repositorio. |
| `.dockerignore` | Selección de los archivos necesarios para construir la imagen. |
| `Dockerfile` | Instrucciones para construir la imagen personalizada de Airflow. |
| `dags/` | Definición del flujo de trabajo ETL en Python. |
| `data/` | Archivo CSV con los datos de entrada. |
| `postgres-init/` | Script SQL de inicialización de la base de datos. |
| `k8s/` | Manifiesto de despliegue en Kubernetes. |
| `evidencias/` | Capturas de las comprobaciones realizadas. |
| `COMANDOS.md` | Registro de comandos y resultados. |
| `FALLOS.md` | Diagnóstico y resolución de incidencias. |

## Preparación del entorno

Para obtener una copia del proyecto se deben ejecutar los siguientes comandos:

```bash
git clone https://github.com/guillevl/proyecto-final-etl-airflow-gvl.git
cd proyecto-final-etl-airflow-gvl
```

A continuación, se debe crear el archivo de variables de entorno a partir de la plantilla proporcionada:

```bash
cp .env.example .env
```

Es necesario editar el archivo `.env` y asignar una contraseña local de prueba a la variable `POSTGRES_PASSWORD`.

Este archivo está excluido del control de versiones mediante `.gitignore` para evitar la publicación de credenciales.

Para comprobar que Git lo ignora correctamente se puede ejecutar:

```bash
git check-ignore -v .env
```

La comprobación realizada durante el desarrollo se encuentra disponible en el siguiente enlace:

- [Verificación de la exclusión de credenciales](evidencias/01-verificacion-gitignore.png)

## Arrancar el proyecto

El proyecto utiliza Docker Compose para gestionar dos servicios:

- **PostgreSQL:** almacena los metadatos de Airflow y los productos procesados por la ETL.
- **Apache Airflow:** permite gestionar, ejecutar y supervisar las tareas del proceso ETL.

PostgreSQL dispone de dos bases de datos:

| Base de datos | Finalidad |
|---|---|
| `airflow` | Almacenamiento de los metadatos de Airflow. |
| `datos` | Almacenamiento de los productos procesados. |

El servicio PostgreSQL incorpora un `healthcheck` mediante `pg_isready` que comprueba su disponibilidad. Airflow utiliza `depends_on` con la condición `service_healthy` para esperar a que PostgreSQL esté preparado antes de iniciarse.

### Validar la configuración

Desde la raíz del proyecto, ejecutar:

```bash
docker compose config -q
```

Si la configuración es válida, el comando finalizará con un código de salida 0.

### Iniciar los servicios

```bash
docker compose up -d
```

Para consultar el estado de los contenedores:

```bash
docker compose ps
```

Para revisar los registros de los servicios:

```bash
docker compose logs --tail=50 postgres
docker compose logs --tail=50 airflow
```

### Corrección del fallo de configuración inicial

Durante la primera ejecución del proyecto detecté un error de conexión en la tarea de carga del DAG.

La variable `ETL_DB_HOST` utilizaba el valor `localhost`, que dentro del contenedor Airflow hacía referencia al propio contenedor.

Para resolverlo, sustituí dicho valor por `postgres`, aprovechando la resolución de nombres de los servicios dentro de la red de Docker Compose.

La configuración incluida en este repositorio ya incorpora la corrección.

El diagnóstico completo, las evidencias del error y la solución aplicada están disponibles en [FALLOS.md](FALLOS.md).

### Acceder a Airflow

Una vez iniciados los servicios, abrir la interfaz web:

[http://localhost:8082](http://localhost:8082)

Para ejecutar la ETL:

1. Acceder al apartado Dags.
2. Seleccionar el DAG `etl_productos`.
3. Pulsar el botón Trigger.
4. Esperar a que finalicen las tres tareas.
5. Comprobar que la ejecución aparece en estado exitoso.

## Comprobar la ETL

El DAG `etl_productos` está formado por tres tareas que se ejecutan de manera secuencial.

| Tarea | Función |
|---|---|
| `extraer` | Lee el archivo CSV mediante la librería csv de Python. |
| `transformar` | Elimina los espacios sobrantes, convierte los nombres a mayúsculas y calcula el precio con un 21 % de IVA. |
| `cargar` | Establece la conexión con PostgreSQL mediante psycopg2, crea la tabla productos si no existe e inserta los registros. |

Para consultar los resultados, ejecutar:

```bash
docker compose exec postgres psql -U airflow -d datos \
  -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"
```

### Resultados de la primera ejecución correcta

| ID | Nombre | Precio con IVA |
|---|---|---|
| 1 | TECLADO | 24,20 € |
| 2 | RATON | 12,10 € |
| 3 | PANTALLA | 121,00 € |

Los resultados permitieron comprobar que los nombres se habían normalizado correctamente y que se había aplicado el porcentaje de IVA solicitado.

### Segunda ejecución

Al ejecutar nuevamente el DAG, el número de registros aumentó de tres a seis.

Este comportamiento se produce porque la tarea de carga realiza nuevas inserciones sin comprobar si los productos ya existen. Por tanto, el proceso ETL no es idempotente.

### Evidencias

- [Ejecución correcta del DAG](evidencias/08-ejecucion-dag-correcta.png)
- [Resultados de la primera ejecución](evidencias/09-verificacion-datos-etl.png)
- [Resultados de la segunda ejecución](evidencias/10-segunda-ejecucion-etl.png)

## Persistencia y limpieza

PostgreSQL utiliza un volumen con nombre denominado `postgres_data`, montado en `/var/lib/postgresql`.

Este volumen permite conservar la información almacenada en la base de datos aunque se eliminen y vuelvan a crear los contenedores.

Para detener y eliminar los contenedores conservando los datos:

```bash
docker compose down
```

Para volver a iniciar los servicios:

```bash
docker compose up -d
```

Durante la prueba de persistencia comprobé que, después de ejecutar ambos comandos y sin volver a lanzar el DAG, la tabla seguía conteniendo los mismos seis registros.

- [Evidencia de persistencia de PostgreSQL](evidencias/11-persistencia-postgresql.png)

Si se desea eliminar también el volumen y todos los datos almacenados, se puede utilizar el siguiente comando:

```bash
docker compose down -v
```

**Advertencia:** este último comando elimina las bases de datos almacenadas en el volumen del proyecto.

## Imagen de Docker y Deployment local

### Construcción de la imagen personalizada

Para incorporar el DAG y el archivo CSV directamente en la imagen, completé el archivo `Dockerfile` utilizando como base la imagen oficial de Apache Airflow.

```dockerfile
FROM apache/airflow:3.3.1-python3.14

COPY dags/etl_productos.py /opt/airflow/dags/etl_productos.py
COPY data/productos.csv /opt/airflow/data/productos.csv
```

Las instrucciones `COPY` permiten incorporar ambos archivos durante el proceso de construcción, evitando depender de carpetas locales montadas durante la ejecución del contenedor.

El archivo `.dockerignore` limita el contexto de construcción a los archivos necesarios.

Para construir la imagen desde la raíz del proyecto, ejecutar:

```bash
docker build -t airflow-etl:1.0 .
```

### Verificación de la imagen

Para comprobar que ambos archivos están incluidos en la imagen, ejecutar:

```bash
docker run --rm --entrypoint ls airflow-etl:1.0 /opt/airflow/dags/etl_productos.py /opt/airflow/data/productos.csv
```

El resultado obtenido fue:

```text
/opt/airflow/dags/etl_productos.py
/opt/airflow/data/productos.csv
```

Esta comprobación permitió verificar la presencia de ambos archivos sin iniciar los servicios de Airflow ni utilizar volúmenes externos.

- [Evidencia de construcción y verificación de la imagen](evidencias/12-construccion-verificacion-imagen.png)

### Deployment local en Kubernetes

Pendiente de completar.

## Conclusiones

Resume qué aprendiste y qué mejorarías.