Dado que las sesiones y los pedidos de recovery expiran luego de un tiempo dado, se programaron 2 tareas en el servidor para limpiar las ​*collections* correspondientes de los pedidos que no se encuentren activos. Para ello se utilizó el paquete APScheduler:
- La tarea que limpia sesiones vencidas corre 1 vez por hora.
- La tarea que limpia pedidos de recuperación de contraseña y estadísticas corre 1 vez por día.

Estas tareas son definidas y lanzadas desde el ​*init hook* de Gunicorn, para evitar que se genere una instancia por worker.
