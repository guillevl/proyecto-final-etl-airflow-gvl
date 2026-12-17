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

Pendiente de aplicar la corrección.

### Verificación

Pendiente de comprobar el funcionamiento tras la corrección.

### Resumen de la incidencia

| Síntoma | Diagnóstico: comando/log | Causa | Solución aplicada | Verificación |
|---|---|---|---|---|
| Fallo de la tarea `cargar` | Logs de Airflow, `docker compose ps` y consulta de variables de entorno. | Uso de `localhost` como servidor de PostgreSQL desde el contenedor Airflow. | Pendiente | Pendiente |