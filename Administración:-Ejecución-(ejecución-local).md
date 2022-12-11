Luego de completados los pasos de instalación y configuración, podrá procederse a levantar el ambiente. Para ello, se deberán ejecutar los siguientes dos comandos, desde el directorio en que se bajó el repositorio:

`docker-compose build`  
`docker-compose up`

El primer comando generará el ambiente, por lo que la primera vez puede tardar aproximadamente unos 5 minutos mientras todas las imágenes y dependencias son bajadas de Internet. El segundo levantará el ambiente, dejándolo listo para recibir conexiones. El ​shell será ocupado por el output de ambos containers.

Aquí podrá visualizarse en forma de log los valores configurados, por ejemplo:

```

```

Si se deseara ejecutar el ambiente en forma de ​daemon​, el segundo comando debe reemplazarse por el siguiente:

`docker-compose up -d`

Para ejecutar las pruebas que vienen incluidas con la aplicación, pueden ejecutarse los siguientes comandos:

`docker exec -u root -it app-server-flask sh -c "coverage run --omit */virtualenv/*,*/usr/* -m unittest tests/*.py -v"`
`docker exec -u root -it app-server-flask sh -c "coverage report"`

Esquemáticamente, a nivel ambiente, el resultado obtenido será:

![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AppServer/blob/develop/docs/CloudSync.AppServer.v1.00.docker.diagram.drawio.png "Esquema ambiente de desarrollo")

De esta forma, y con una configuración adecuada de puertos, podrían levantarse los tres servers de la solución en el mismo equipo, para realizar por ejemplo tareas de desarrollo.
