Luego de completados los pasos de instalación y configuración, podrá procederse a levantar el ambiente. Para ello, se deberán ejecutar los siguientes dos comandos, desde el directorio en que se bajó el repositorio:

`docker-compose build`  
`docker-compose up`

El primer comando generará el ambiente, por lo que la primera vez puede tardar aproximadamente unos 5 minutos mientras todas las imágenes y dependencias son bajadas de Internet. El segundo levantará el ambiente, dejándolo listo para recibir conexiones. El ​shell será ocupado por el output de ambos containers.

Aquí podrá visualizarse en forma de log los valores configurados, por ejemplo:

```
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [DEBUG] Log system configured for Gunicorn.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [WARNING] **************************************
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [WARNING] * This server is: DEV
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [WARNING] **************************************
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Database server: auth-server-mongodb:27017
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [DEBUG] Database name: auth-server-db
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [DEBUG] Log database name: auth-server-log
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [DEBUG] Database username: authserveruser
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [DEBUG] Database using SSL: false
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Database replica set: None
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [DEBUG] Database auth source: None
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [DEBUG] API key is: "ef00a570-7cfc-4638-8cad-d085fd98b6e3".
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Session length for users is: 120 minutes.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Session length for admins is: 10 minutes.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Recovery length is: 7200 minutes.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Prune interval for sessions is: 60 seconds.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Prune interval for recovery and stats is: 120 seconds.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Time period to keep stats is: 30 days.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Mail server: "auth-server-mailhog".
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Port: 1025.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Use TLS: False.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Use SSL: False.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Recovery base URL: "http://127.0.0.1".
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Google login configured.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Client ID: "*".
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [DEBUG] Max avatar width is: "256" pixels.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [DEBUG] Max avatar height is: "256" pixels.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [DEBUG] Max avatar size is: "524288" Bytes.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] CORS allowed origins: *
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] Force HTTPS: False
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [WARNING] Force HTTPS is DISABLED. Please review Talisman config.
auth-server-flask    | [2022-12-08 14:37:49 +0000] [1] [INFO] prune_sessions: starting...
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [INFO] prune_sessions: deleted 0 expired sessions.
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [INFO] prune_sessions: done.
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [DEBUG] Prune expired sessions: task data successfully logged to DB.
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [INFO] prune_recovery_stats: starting...
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [INFO] prune_recovery: deleted 0 expired requests.
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [INFO] prune_stats: deleted 0 expired stats records.
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [INFO] prune_recovery_stats: done.
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [DEBUG] Prune expired recovery requests: task data successfully logged to DB.
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [DEBUG] Configuring BackgroundScheduler for Gunicorn.
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [DEBUG] Configuring session prune job, interval 60 seconds.
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [DEBUG] Configuring recovery and stats prune job, interval 120 seconds.
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [DEBUG] Arbiter booted
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [INFO] Listening at: http://0.0.0.0:8000 (1)
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [INFO] Using worker: gthread
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [INFO] Server is ready. Spawning workers
auth-server-flask    | [2022-12-08 14:37:50 +0000] [14] [INFO] Booting worker with pid: 14
auth-server-flask    | [2022-12-08 14:37:50 +0000] [14] [INFO] Worker spawned (pid: 14)
auth-server-flask    | [2022-12-08 14:37:50 +0000] [15] [INFO] Booting worker with pid: 15
auth-server-flask    | [2022-12-08 14:37:50 +0000] [15] [INFO] Worker spawned (pid: 15)
auth-server-flask    | [2022-12-08 14:37:50 +0000] [16] [INFO] Booting worker with pid: 16
auth-server-flask    | [2022-12-08 14:37:50 +0000] [16] [INFO] Worker spawned (pid: 16)
auth-server-flask    | [2022-12-08 14:37:50 +0000] [17] [INFO] Booting worker with pid: 17
auth-server-flask    | [2022-12-08 14:37:50 +0000] [17] [INFO] Worker spawned (pid: 17)
auth-server-flask    | [2022-12-08 14:37:50 +0000] [1] [DEBUG] 4 workers
```

Si se deseara ejecutar el ambiente en forma de ​daemon​, el segundo comando debe reemplazarse por el siguiente:

`docker-compose up -d`

Para ejecutar las pruebas que vienen incluidas con la aplicación, pueden ejecutarse los siguientes comandos:

`docker ​exec​ -u root -it auth-server-flask bash -c ​"coverage run --omit */virtualenv/* -m unittest tests/*.py -v"`  
`docker ​exec​ -u root -it auth-server-flask bash -c ​"coverage report"`

Esquemáticamente, a nivel ambiente, el resultado obtenido será:

![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AuthServer/blob/develop/docs/CloudSync.AuthServer.v1.00.docker.diagram.drawio.png "Esquema ambiente de desarrollo")

De esta forma, y con una configuración adecuada de puertos, podrían levantarse los tres servers de la solución en el mismo equipo, para realizar por ejemplo tareas de desarrollo.
