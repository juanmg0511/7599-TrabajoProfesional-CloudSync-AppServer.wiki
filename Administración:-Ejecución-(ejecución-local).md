Luego de completados los pasos de instalación y configuración, podrá procederse a levantar el ambiente. Para ello, se deberán ejecutar los siguientes dos comandos, desde el directorio en que se bajó el repositorio:

`docker-compose build`  
`docker-compose up`

El primer comando generará el ambiente, por lo que la primera vez puede tardar aproximadamente unos 5 minutos mientras todas las imágenes y dependencias son bajadas de Internet. El segundo levantará el ambiente, dejándolo listo para recibir conexiones. El ​shell será ocupado por el output de ambos containers.

Aquí podrá visualizarse en forma de log los valores configurados, por ejemplo:

```
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] Log system configured for Gunicorn.
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [WARNING] **************************************
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [WARNING] * This server is: DEV
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [WARNING] **************************************
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] Database server: app-server-mongodb
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] Database name: app-server-db
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] Log database name: app-server-log
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] Database username: appserveruser
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] Database using SSL: false
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] Database replica set: None
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] Database auth source: None
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] API key for AuthServer is: "ef00a570-7cfc-4638-8cad-d085fd98b6e3".
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] AuthServer base URL is: "http://192.168.10.12:81".
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] AuthServer API path is: "api".
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] AuthServer API version is: "v1".
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] Prune interval for stats is: 120 seconds.
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] Time period to keep stats is: 30 days.
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] CORS allowed origins: *
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] Force HTTPS: False
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [WARNING] Force HTTPS is DISABLED. Please review Talisman config.
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] prune_stats: starting...
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] prune_stats: deleted 0 expired stats records.
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] prune_stats: done.
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] Prune expired stat records: task data successfully logged to DB.
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] Configuring BackgroundScheduler for Gunicorn.
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] Configuring stats prune job, interval 120 seconds.
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] Arbiter booted
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] Listening at: http://0.0.0.0:8000 (1)
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] Using worker: gthread
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [INFO] Server is ready. Spawning workers
app-server-flask    | [2022-12-11 18:25:41 +0000] [11] [INFO] Booting worker with pid: 11
app-server-flask    | [2022-12-11 18:25:41 +0000] [11] [INFO] Worker spawned (pid: 11)
app-server-flask    | [2022-12-11 18:25:41 +0000] [12] [INFO] Booting worker with pid: 12
app-server-flask    | [2022-12-11 18:25:41 +0000] [12] [INFO] Worker spawned (pid: 12)
app-server-flask    | [2022-12-11 18:25:41 +0000] [13] [INFO] Booting worker with pid: 13
app-server-flask    | [2022-12-11 18:25:41 +0000] [13] [INFO] Worker spawned (pid: 13)
app-server-flask    | [2022-12-11 18:25:41 +0000] [14] [INFO] Booting worker with pid: 14
app-server-flask    | [2022-12-11 18:25:41 +0000] [14] [INFO] Worker spawned (pid: 14)
app-server-flask    | [2022-12-11 18:25:41 +0000] [1] [DEBUG] 4 workers
```

Si se deseara ejecutar el ambiente en forma de ​daemon​, el segundo comando debe reemplazarse por el siguiente:

`docker-compose up -d`

Para ejecutar las pruebas que vienen incluidas con la aplicación, pueden ejecutarse los siguientes comandos:

`docker exec -u root -it app-server-flask sh -c "coverage run --omit */virtualenv/*,*/usr/* -m unittest tests/*.py -v"`  
`docker exec -u root -it app-server-flask sh -c "coverage report"`

Esquemáticamente, a nivel ambiente, el resultado obtenido será:

![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AppServer/blob/develop/docs/CloudSync.AppServer.v1.00.docker.diagram.drawio.png "Esquema ambiente de desarrollo")

De esta forma, y con una configuración adecuada de puertos, podrían levantarse los tres servers de la solución en el mismo equipo, para realizar por ejemplo tareas de desarrollo.
