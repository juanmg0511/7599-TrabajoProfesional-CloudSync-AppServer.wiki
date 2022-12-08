Además de mantener una base del registro de los usuarios y administradores, otra de las funcionalidades esenciales del AuthServer es el manejo de sesiones. Se decidió por la implementación de sesiones del tipo *stateful*. De esta manera, el servidor se encarga de la creación, chequeo y eliminación de las sesiones.

Un objeto de sesión tiene la forma:

```
{
    "username": "cloudsyncgod",
    "user_role": "admin",
    "session_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE2NzA1MzI3MDIsIm5iZiI6MTY3MDUzMjcwMiwianRpIjoiZDllYTBjNDAtNjQ5Ny00MmE3LTlmOWQtMzgyN2IzNDkzNDAxIiwiaWRlbnRpdHkiOiJqdWFuMDUxMSIsImZyZXNoIjpmYWxzZSwidHlwZSI6ImFjY2VzcyJ9.PjveMCfcIDjZI1zLyQXK93a9NbRnTS_l34gL7iczgAU",
    "expires": "2022-12-08T22:51:42.826341",
    "date_created": "2022-12-08T20:51:42.828303",
    "id": "63924e5e5b10abfe67fa8fe7"
}
```

Como se puede observar, la información de sesión comprende el nombre de usuario, su nivel de permisos (user o admin), un ​token y las fechas de expiración y creación. Al momento de crear una sesión (​login​), esta información es pasada al cliente.

Se eligió para los ​token de sesión utilizar un token de tipo JWT. El secret se puede configurar en el servidor mediante una variable de entorno, y se aclara que el token se configura sin vencimiento, dado que esta funcionalidad es chequeada por el server, debido al uso de sesiones del tipo *stateful*.

El tiempo de validez de la sesión está definido por un delta parametrizable, según el tipo de usuario. Al hacer ​login​, se asigna a la sesión un tiempo de validez de un delta, que es refrescado en un delta cada vez que la sesión es chequeada. Si el usuario no registra actividad y el tiempo de expiración vence, la sesión queda inhabilitada y se debe hacer login nuevamente, generando una nueva sesión.

Para el ambiente productivo, estos valores están fijados en 10 minutos para usuarios administradores y 1 semana para los usuarios del juego. De esta manera, se puede crear la ilusión de una sesión “infinita” sin implementarla realmente, ya que si el usuario no usa la aplicación por más de 1 semana deberá iniciar sesión nuevamente, pero si la usa regularmente no deberá volver a hacerlo.
