Se presenta en esta sección el diseño de base de datos utilizada, como se mencionó en las secciones anteriores, se trata de dos bases MongoDB:
- Data: esta base contiene los datos de las entidades almacenadas por el servidor.
- Log: esta base almacena los request logs y las estadísticas.

Las *collections* utilizadas son:

| Nombre | Base | Descripción |
| --- | --- | --- |
| Users | Data | Almacena documentos que representan los usuarios registrados de la aplicación. |
| Adminusers | Data | Almacena documentos que representan los usuarios administradores de la aplicación. |
| Sessions | Data | Almacena documentos que representan las sesiones de ambos tipos de usuarios. |
| Recovery | Data | Almacena documentos que representan los pedidos de recuperación de contraseña de los usuarios de la aplicación. |
| RequestLog | Stats | Almacena tres tipos de documentos: ​**requests​**, ​**task**​ y **mail**​, que representan los eventos procesados por el AuthServer. |
| Stats | Stats | Almacena documentos que representan las estadísticas diarias de uso del AuthServer. |
