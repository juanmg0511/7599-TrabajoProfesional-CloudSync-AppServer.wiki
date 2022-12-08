Completos los pasos de instalación y configuración, se obtendrá un un ambiente integrado de front end y base de datos, escuchando conexiones en el puerto 80 del equipo sobre el que sea ejecutado docker-compose.

El mismo tendrá dos bases de datos vacías, inicializadas con las estructuras correspondientes (estos valores son configurados por variables de entorno en ​docker-compose.yml​, pero se recomienda no cambiarlos para tareas de desarrollo o pruebas):
- Nombre de la base: “auth-server-db”
- Nombre de la base de logs: “auth-server-log”
- Usuario administrador y password: “sa” / “123456”
- Usuario de aplicación y password: “authserveruser” / ”123456”

Las variables en ​docker-compose.yml ​que controlan estos valores son:

| Clave | Valor default | Descripción |
| --- | --- | --- |
| MONGODB_DATABASE | "auth-server-db" | El nombre de la base de datos a la que se conectará el frontend. |
| MONGODB_LOG_DATABASE | "auth-server-log" | El nombre de la base de datos de log a la que se conectará el frontend. |
| MONGODB_USERNAME | "authserveruser" | Usuario que utilizará el frontend para conectarse a la base de datos. |
| MONGODB_PASSWORD | "123456" |  Contraseña a utilizar por el frontend para conectarse a la base de datos. |
| MONGODB_HOSTNAME | "auth-server-mongodb:27017" | Hostname y puerto a utilizar por el frontend para conectarse a la base de datos. |
| MONGODB_SSL | "false" | Configura si la conexión debe efectuarse utilizando SSL. |
| MONGODB_REPLICA_SET | "None" | Configura el replica set de MongoDB. |
| MONGODB_AUTH_SOURCE | "None" | Configura el auth source de MongoDB. |
| MONGO_INITDB_ROOT_USERNAME | sa | Nombre de usuario administrador para el servidor de base de datos. |
| MONGO_INITDB_ROOT_PASSWORD | 123456 | Contraseña para el usuario administrador para el servidor de base de datos. |
| MONGO_NON_ROOT_USERNAME | authserveruser | Nombre de usuario de aplicación para el servidor de base de datos. |
| MONGO_NON_ROOT_PASSWORD | 123456 | Contraseña de usuario de aplicación para el servidor de base de datos. |
| MONGODB_DATABASE | auth-server-db | Nombre de base de datos inicial para el servidor de base de datos. |
| MONGODB_LOG_DATABASE | auth-server-log | Nombre de base de datos de log inicial para el servidor de base de datos. |
| MONGODB_DATA_DIR | /data/db | Directorio para almacenar las bases de datos en el servidor. |
| MONDODB_LOG_DIR | /dev/null | Directorio para almacenar los logs del servidor. |

El AuthServer contará además con un solo usuario administrador, generado con los siguientes datos:

```
{
    'username':'cloudsyncgod',
    'password':'*',
    'first_name':'CloudSync',
    'last_name':'God',
    'email':'cloudsync.god@heaven.org', 
    'Account_closed':​false​,
    'date_created':'​2021-10-21T23:33:14.921956​',
    'date_updated': ​null
}
```

Los datos presentes en la base se guardarán en un volumen, el cual persiste entre ejecuciones del ambiente. Para resetear la base de datos, basta con eliminar de docker-compose el volumen del _container_ de la base de datos (mongodbdata).
