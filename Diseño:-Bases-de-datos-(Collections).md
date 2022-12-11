Se presenta en esta sección el diseño de base de datos utilizada, como se mencionó en las secciones anteriores, se trata de dos bases MongoDB:
- Data: esta base contiene los datos de las entidades almacenadas por el servidor.
- Log: esta base almacena los request logs y las estadísticas.

Las *collections* utilizadas son:

| Nombre | Base | Descripción |
| --- | --- | --- |
| Gameprogress | Data | Almacena documentos que representan el progreso de los usuarios (savegames) registrados de la aplicación. |
| Highscores | Data | Almacena documentos que representan los puntajes de los usuarios registrados de la aplicación. |
| RequestLog | Stats | Almacena dos tipos de documentos: ​**requests​** y ​**task**​​, que representan los eventos procesados por el AppServer. |
| Stats | Stats | Almacena documentos que representan las estadísticas diarias de uso del AppServer. |
