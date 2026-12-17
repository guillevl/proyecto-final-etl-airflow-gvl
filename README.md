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

1. Ejecuta `docker compose config -q`.
2. Ejecuta `docker compose up -d`.
3. Abre Airflow en [http://localhost:8082](http://localhost:8082).
4. Ejecuta el DAG `etl_productos`.

Describe aquí cómo preparaste y arrancaste el proyecto, y cómo resolviste el fallo de configuración del material inicial.

## Comprobar la ETL

```bash
docker compose exec postgres psql -U airflow -d datos \
  -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"
```

Explica qué transformación realiza el DAG y adjunta o enlaza la evidencia de la ejecución y de los resultados.

## Persistencia y limpieza

Describe el resultado de detener y volver a iniciar Compose. Indica también cómo detener el proyecto sin borrar los datos y qué comando los eliminaría.

## Imagen de Docker y Deployment local

Documenta cómo construiste `airflow-etl:1.0`, verificaste el DAG y el CSV dentro de la imagen y arrancaste Airflow con el Deployment en Minikube.

Incluye cómo consultaste la interfaz mediante `port-forward` y cómo retirar el Deployment al terminar. La ETL solo se ejecuta en Compose.

## Conclusiones

Resume qué aprendiste y qué mejorarías.