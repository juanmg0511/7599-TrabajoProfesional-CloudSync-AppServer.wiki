Completos los pasos de instalación y configuración, se obtendrá un un ambiente integrado de front end y base de datos, escuchando conexiones en el puerto 80 del equipo sobre el que sea ejecutado docker-compose.

El mismo tendrá dos bases de datos vacías, inicializadas con las estructuras correspondientes (estos valores son configurados por variables de entorno en ​docker-compose.yml​, pero se recomienda no cambiarlos para tareas de desarrollo o pruebas):
- Nombre de la base: “auth-server-db”
- Nombre de la base de logs: “auth-server-log”
- Usuario administrador y password: “sa” / “123456”
- Usuario de aplicación y password: “authserveruser” / ”123456”

Las variables en ​docker-compose.yml ​que controlan estos valores son:

| Clave | Valor default | Descripción |
| --- | --- | --- |
| MONGODB_DATABASE | debug | El nivel de log a usar por Gunicorn: "debug", "info", "warning", "error", "critical". |
| aaa | aaa | aaa |
| aaa | aaa | aaa |
| aaa | aaa | aaa |
| aaa | aaa | aaa |
| aaa | aaa | aaa |
| aaa | aaa | aaa |
| aaa | aaa | aaa |
| aaa | aaa | aaa |
| aaa | aaa | aaa |
| aaa | aaa | aaa |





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
