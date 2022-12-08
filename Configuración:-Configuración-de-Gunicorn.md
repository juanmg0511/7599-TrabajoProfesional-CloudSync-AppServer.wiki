A continuación se detallan las configuraciones más importantes de Gunicorn que pueden variarse, sin alterar el funcionamiento del AuthServer:

Estas configuraciones se realizarán sobre el siguiente archivo, localizado en el root del directorio de instalación:

`docker-compose.yml`

Los valores editables son:

| Clave | Valor default | Descripción |
| --- | --- | --- |
| proc_name | auth_server | Nombre del proceso del AuthServer. |