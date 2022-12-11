Dado que es necesario eliminar los registros de estadísticas viejos, se programó una tarea en el servidor para limpiar la ​*collections* correspondiente. Para ello se utilizó el paquete APScheduler:
- Tarea programada que limpia registros de estadísticas y corre 1 vez por día.

Estas tareas son definidas y lanzadas desde el ​*init hook* de Gunicorn, para evitar que se genere una instancia por worker.
