# Fallos y diagnóstico

En este documento recojo las incidencias técnicas detectadas durante el desarrollo de la práctica, el procedimiento seguido para identificar sus causas, las soluciones aplicadas y las comprobaciones realizadas para verificar su funcionamiento.

## 1. Error de conexión entre la ETL y PostgreSQL

### Síntoma

Durante la primera ejecución manual del DAG `etl_productos`, las tareas de extracción y transformación finalizaron correctamente. Sin embargo, la tarea de carga falló al intentar establecer la conexión con PostgreSQL.

| Tarea | Estado | Duración |
|---|---|---|
| `extraer` | Exitoso | 5,162 s |
| `transformar` | Exitoso | 0,323 s |
| `cargar` | Fallido | 0,274 s |

Como consecuencia, la ejecución completa del DAG terminó en estado fallido.

### Diagnóstico

En primer lugar, comprobé que la configuración de Docker Compose era válida mediante el siguiente comando:

```bash
docker compose config -q
```

El comando devolvió un código de salida 0.

A continuación, revisé el estado de los contenedores:

```bash
docker compose ps
```

Ambos servicios estaban en ejecución y PostgreSQL presentaba un estado `healthy`.

También comprobé que la base de datos de destino se había creado correctamente mediante el script SQL de inicialización.

```bash
docker compose exec postgres psql -U airflow -d airflow \
  -c "SELECT datname FROM pg_database ORDER BY datname;"
```

Entre los resultados aparecían las bases de datos `airflow` y `datos`.

Posteriormente, consulté los registros de la tarea `cargar` desde la interfaz de Airflow, donde encontré el siguiente error:

```text
OperationalError: connection to server at "localhost"
(::1), port 5432 failed: Connection refused

connection to server at "localhost"
(127.0.0.1), port 5432 failed: Connection refused
```

El error se producía en la línea 41 del archivo `dags/etl_productos.py`, durante el establecimiento de la conexión mediante `psycopg2.connect()`.

Para comprobar los valores utilizados realmente por el contenedor, ejecuté:

```bash
docker compose exec airflow printenv ETL_DB_HOST ETL_DB_PORT ETL_DB_NAME
```

El resultado obtenido fue:

```text
localhost
5432
datos
```

### Causa

Tras revisar el archivo `docker-compose.yml`, las variables de entorno y el código del DAG, identifiqué que la variable `ETL_DB_HOST` estaba configurada con el valor `localhost`.

Dentro de un contenedor Docker, `localhost` hace referencia al propio contenedor. Por tanto, la tarea de carga intentaba conectarse al puerto 5432 del contenedor Airflow, mientras que PostgreSQL se encontraba ejecutándose en otro contenedor.

Docker Compose crea una red interna que permite la comunicación entre servicios mediante sus nombres. En este proyecto, el servicio de PostgreSQL se denomina `postgres`.

También comprobé que la conexión de Airflow a su base de metadatos utilizaba correctamente `postgres:5432`, lo que explicaba que la interfaz funcionase mientras que la tarea de carga fallaba.

### Evidencias del diagnóstico

- [Estado de los contenedores](evidencias/03-contenedores-activos.png)
- [Comprobación de las bases de datos](evidencias/04-bases-datos-iniciales.png)
- [Primera ejecución fallida del DAG](evidencias/06-ejecucion-dag-fallida.png)
- [Error de conexión registrado en Airflow](evidencias/07-error-conexion-postgresql.png)

### Solución aplicada

Para solucionar el problema, sustituí el valor `localhost` por `postgres` en la variable `ETL_DB_HOST`, utilizando el nombre del servicio definido en Docker Compose.

Realicé las siguientes modificaciones:

| Archivo | Valor anterior | Valor corregido |
|---|---|---|
| `.env` | `ETL_DB_HOST=localhost` | `ETL_DB_HOST=postgres` |
| `.env.example` | `ETL_DB_HOST=localhost` | `ETL_DB_HOST=postgres` |
| `docker-compose.yml` | `${ETL_DB_HOST:-localhost}` | `${ETL_DB_HOST:-postgres}` |

Modifiqué el archivo `.env` para corregir mi entorno local y actualicé `.env.example` y el valor predeterminado de `docker-compose.yml` para garantizar que la configuración funcionase también al descargar el proyecto desde el repositorio.

No fue necesario modificar el código Python del DAG.

Después de realizar los cambios, validé nuevamente la configuración:

```bash
docker compose config -q
```

El comando devolvió un código de salida 0.

A continuación, recreé el contenedor de Airflow para aplicar las nuevas variables de entorno:

```bash
docker compose up -d --force-recreate airflow
```

### Verificación

Comprobé que el contenedor de Airflow utilizaba los nuevos parámetros de conexión mediante el siguiente comando:

```bash
docker compose exec airflow printenv ETL_DB_HOST ETL_DB_PORT ETL_DB_NAME
```

El resultado obtenido fue:

```text
postgres
5432
datos
```

Posteriormente, ejecuté de nuevo el DAG `etl_productos` desde la interfaz de Airflow.

Las tres tareas finalizaron correctamente y la ejecución completa tuvo una duración de 7,324 segundos.

| Tarea | Antes de la corrección | Después de la corrección |
|---|---|---|
| extraer | Exitoso | Exitoso |
| transformar | Exitoso | Exitoso |
| cargar | Fallido | Exitoso |

Finalmente, consulté la tabla `productos` de PostgreSQL y comprobé que se habían insertado los tres registros con los nombres normalizados y los precios correspondientes al 21 % de IVA.

Con estos resultados confirmé que el problema se debía a la dirección del servidor configurada para la conexión entre los contenedores.

### Evidencias de la solución

- [Ejecución correcta del DAG](evidencias/08-ejecucion-dag-correcta.png)
- [Verificación de los productos almacenados](evidencias/09-verificacion-datos-etl.png)

### Resumen de la incidencia

| Síntoma | Diagnóstico: comando/log | Causa | Solución aplicada | Verificación |
|---|---|---|---|---|
| Fallo de la tarea `cargar` | Logs de Airflow, `docker compose ps` y consulta de variables de entorno. | Uso de `localhost` para conectar con PostgreSQL desde otro contenedor. | Sustituir `localhost` por `postgres` y recrear el contenedor de Airflow. | Ejecución exitosa de las tres tareas e inserción de los tres productos en PostgreSQL. |