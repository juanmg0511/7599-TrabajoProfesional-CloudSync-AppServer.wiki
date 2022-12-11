Estas configuraciones se realizarán sobre el siguiente archivo, localizado en el root del directorio de instalación:

`docker-compose.yml`

En la tabla expuesta a continuación pueden consultarse todos los valores configurables.

| Clave | Valor default | Descripción |
| --- | --- | --- |
| GUNICORN_LOG_LEVEL | debug | El nivel de log a usar por Gunicorn: "debug", "info", "warning", "error", "critical". |
| GUNICORN_WORKERS | 4 | Cantidad de workers a utilizar por Gunicorn para ejecutar las tareas. |
| APP_PORT | 8000 | El puerto que utilizará Gunicorn en el container donde ejecuta. |
| USERNAME_MAX_LENGTH | 64 | Longitud maxima para nombres de usuarios. |
| PRUNE_INTERVAL_STATS_SECONDS | 120 | El intervalo de tiempo en segundos entre ejecuciones de la tarea programada que limpia pedidos de recuperación de contraseña vencidas y registros estadísticas viejos. |
| STATS_DAYS_TO_KEEP | 30 | La cantidad de días de registros de estadísticas históricos a mantener. |
| API_AUTH_CLIENT_ID | ef00a570-7cfc-4638-8cad-d085fd98b6e3 | API key del AuthServer. |
| API_AUTH_CLIENT_URL | http://127.0.0.1:81 | URL del AuthServer. |
| API_AUTH_CLIENT_PATH | api | API path del AuthServer. |
| API_AUTH_CLIENT_VERSION | v1 | API version del AuthServer. |
| PAGE_MAX_SIZE | 100 | Tamaño máximo de pagina para la devolución de resultados. |
| CORS_ALLOWED_ORIGINS | "*" | Origenes habilitados en CORS: Lista en formato CSV o "*" para habilitar cualquier origen. |
| TALISMAN_FORCE_HTTPS | "False" | Configuracion de Talisman respecto a HTTPS. |
