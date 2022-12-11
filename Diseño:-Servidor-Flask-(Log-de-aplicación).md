La aplicación cuenta con un sistema de log unificado que escribe a la consola y al archivo de log interno de Gunicorn. Tanto los logs presentes en el código, los generados por Flask y los generados por Gunicorn son dirigidos al mismo ​*stream*.​ Se soportan los niveles de log: “debug”, “info”, “warning”, “error”, “critical”. Este nivel es parametrizable mediante una variable de entorno, por lo que difiere en los distintos ambientes.

Se intentó hacer los logs lo más descriptivos posible, incluyendo abundante información de ​debug,​ a fin de facilitar las tareas de desarrollo. Todos los mensajes de log de la aplicación incluyen el valor del header X-Request-ID, con el propósito de identificarlos rápida e inequívocamente.

Se pueden pedir los logs a Heroku mediante el comando (el ejemplo es para el ambiente productivo, su uso en QA es análogo):  
`heroku logs -a fiuba-pr-7599-cs-app-server`

En Heroku, se intaló el _plugin_ Papertrail, en su free tier, que incluye funcionalidad muy completa para el manejo de los logs de Aplicación. Se puede consutar sobre esta herramienta en:  
https://www.papertrail.com
