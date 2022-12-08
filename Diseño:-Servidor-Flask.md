La API RESTful disponibilizada por el AuthServer fue codificada en Python 3 en su totalidad, por lo que también utiliza las facilidades de Flask y muchos de los módulos adicionales que existen para dicho ​*micro framework*.

En la siguiente tabla se presenta una lista de los paquetes más importantes utilizados por el AuthServer:

| Nombre | Versión utilizada | Propósito |
| --- | --- | --- |
| Flask | 1.1.2 | Framework base. |
| Flask-Cors | 3.0.9 | Configuración de CORS (cross-origin resource sharing). |
| Flask-JWT-Extended | 3.25.1 | Configuración de token JWT para sesiones y recuperación de contraseñas. |
| Flask-Log-Request-ID | 0.10.1 | Captura de los request ID enviados en los *​headears*,​ de existir. |
| Flask-Mail | 0.9.1 | Envío de notificaciones de correo electrónico, para la funcionalidad de recupero de contraseña. |
| Flask-PyMongo | 2.3.0 | Conexión a la base de datos. |
| Flask-RESTful | 0.3.8 | Facilita la implementación de una API RESTful sobre Flask. |
| Flask-Swagger-Ui | 4.11.1 | Disponibiliza la UI de Swagger en el servidor. |
| Flask-Talisman | 1.0.0 | Permite la configuración de CSP en el servidor. |

Asimismo, se destaca el uso los siguientes paquetes, no pertenecientes a Flask:

| Nombre | Versión utilizada | Propósito |
| --- | --- | --- |
| APScheduler | 3.6.3 | Ejecución de las tareas programadas lanzadas por el servidor. |
| coverage | 5.1 | Permite calcular el porcentaje de cobertura de código de los test unitarios y de integración. |
| coveralls | 2.0.0 | Integración con la plataforma coveralls. |
| gunicorn | 20.0.4 | Servidor web. |
| passlib | 1.7.2 | Hashing​ de contraseñas. |
| password-validator | 1.0 | Implementación de política​ de contraseñas. |
| python-usernames | 0.3.1 | Validación de nombres de usuario. |
| Validators | 0.19.0 | Validación de input de usuario. |
| google-auth | 1.16.0 | Integración de Sign In with Google. |
