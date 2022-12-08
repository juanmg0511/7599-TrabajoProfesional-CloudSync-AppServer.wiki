Estas configuraciones se realizarán sobre el siguiente archivo, localizado en el root del directorio de instalación:

`docker-compose.yml`

Los valores editables son:

| Clave | Valor default | Descripción |
| --- | --- | --- |
| ports | 80:8000 | Vincula el valor del puerto del container con el frontend (8000) con el equipo local (80). |
| ports | 8025:8025 | Vincula el valor del puerto del container con el servidor MailHog (8025) con el equipo local (8025). |
| ports | 27017:27017 | Vincula el valor del puerto del container con la base de datos (27017) con el equipo local (27017). Comentado por default, no se expone la DB al equipo local. |


