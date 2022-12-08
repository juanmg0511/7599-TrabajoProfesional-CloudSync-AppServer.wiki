Estas configuraciones se realizarán sobre el siguiente archivo, localizado en el root del directorio de instalación:

`docker-compose.yml`

En la tabla expuesta a continuación pueden consultarse todos los valores configurables. Los resaltados en negrita no tienen valor asignado por default, por lo que se recomienda completarlos. En caso de que esto no se hiciera, el sistema mostrará los ​WARNINGS correspondientes en los logs y no podrá utilizarse la funcionalidad asociada.

En particular, se trata de la integración de Sign In with Google:
- Si el client ID de Google no es correcto o está vacío, el login de usuarios que utilicen el servicio de Sign In with Google siempre devolverá código 401.

| Clave | Valor default | Descripción |
| --- | --- | --- |
| GUNICORN_LOG_LEVEL | debug | El nivel de log a usar por Gunicorn: "debug", "info", "warning", "error", "critical". |
| GUNICORN_WORKERS | 4 | Cantidad de workers a utilizar por Gunicorn para ejecutar las tareas. |
| APP_PORT | 8000 | El puerto que utilizará Gunicorn en el container donde ejecuta. |
| APP_SERVER_API_KEY | ef00a570-7cfc-4638-8cad-d085fd98b6e3 | La clave que protege la API. |
| SESSION_LENGTH_USER_MINUTES | 120 | El tiempo de duración en minutos de un delta de sesión de usuario. |
| SESSION_LENGTH_ADMIN_MINUTES | 10 | El tiempo de duración en minutos de un delta de sesión de administrador. |
| RECOVERY_LENGTH_MINUTES | 7200 | El tiempo de validez en minutos de un pedido de recuperación de contraseña. |
| PRUNE_INTERVAL_SESSIONS_SECONDS | 60 | El intervalo de tiempo en segundos entre ejecuciones de la tarea programada que limpia sesiones vencidas. |
| PRUNE_INTERVAL_RECOVERY_STATS_SECONDS | 120 | El intervalo de tiempo en segundos entre ejecuciones de la tarea programada que limpia pedidos de recuperación de contraseña vencidas y registros estadísticas viejos. |
| STATS_DAYS_TO_KEEP | 30 | La cantidad de días de registros de estadísticas históricos a mantener. |
| SENDMAIL_ACTIVE | "1" | Utilizar la funcionalidad de envío de correos de recuperación de contraseña. |
| SENDMAIL_SERVER | "auth-server-mailhog" | Ruta del servidor SMTP. |
| SENDMAIL_FROM | "do-not-reply@cloudsync.com" | Dirección de envío de los correos de recuperación de contraseña. |
| SENDMAIL_PORT | 1025 | Puerto utilizado por el servidor SMTP. |
| SENDMAIL_USERNAME | "*" | Usuario para el servidor SMTP. |
| SENDMAIL_PASSWORD | "*" | Contraseña para el servidor SMTP. |
| SENDMAIL_USE_TLS | "0" | Define si utilizar TLS en el servidor SMTP. |
| SENDMAIL_USE_SSL | "0" | Define si utilizar SSL en el servidor SMTP. |
| SENDMAIL_BASE_URL | "http://127.0.0.1" | URL de base en los links del mail de recuperación de contraseña. |
| USERNAME_MAX_LENGTH | 64 | Longitud maxima para nombres de usuarios. |
| PASSWORD_POLICY_MIN | 5 | Política de contraseñas: Caracteres mínimos. |
| PASSWORD_POLICY_MAX | 256 | Política de contraseñas: Caracteres máximos. |
| PASSWORD_POLICY_DIGITS | "False" | Política de contraseñas: Debe contener números. |
| PASSWORD_POLICY_LETTERS | "False" | Política de contraseñas: Debe contener letras. |
| PASSWORD_POLICY_LOWERCASE | "False" | Política de contraseñas: Debe contener letras minúsculas. |
| PASSWORD_POLICY_UPPERCASE | "False" | Política de contraseñas: Debe contener letras mayúsculas. |
| PASSWORD_POLICY_SYMBOLS | "False" | Política de contraseñas: Debe contener símbolos. |
| AVATAR_MAX_WIDTH | 256 | Dimensiones para las imágenes de avatar: Ancho, en píxeles. |
| AVATAR_MAX_HEIGHT | 256 | Dimensiones para las imágenes de avatar: Alto, en píxeles. |
| AVATAR_MAX_SIZE | 524288 | Dimensiones para las imágenes de avatar: Tamaño, en bytes. |
| PAGE_MAX_SIZE | 100 | Tamaño máximo de pagina para la devolución de resultados. |
| JWT_SECRET | "MINSjxVsRZ6QErNX74wBIUBmm62ExN5" | Secret para los token JWT. |
| CORS_ALLOWED_ORIGINS | "*" | Origenes habilitados en CORS: Lista en formato CSV o "*" para habilitar cualquier origen. |
| TALISMAN_FORCE_HTTPS | "False" | Configuracion de Talisman respecto a HTTPS. |
| <b>GOOGLE_CLIENT_ID</b> | "*" | Client ID de Google, utilizado en la funcionalidad de <em>Sign in with Google</em>. |
