En su despliegue en la nube, el proyecto está configurado con Continuous Integration y Continuous Deploy, mediante el uso de la herramienta ​__Travis CI​__.

Dicha plataforma es la encargada de realizar la ejecución de pruebas, subir la imagen dockerizada del proyecto a docker.io y hacer el ​deploy a Heroku, para los dos ambientes disponibles, staging y producción.

Los resultados de las distintas corridas pueden consultarse en:
https://travis-ci.com/github/juanmg0511/7599-TrabajoProfesional-CloudSync-AuthServer

La configuración de travis se encuentra disponible en el repositorio, en la URL:
https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AuthServer/blob/develop/.travis.yml
