El AuthServer debe mantener un registro de los usuarios del sistema, así como también de su información de perfil. Un objeto del tipo usuario tiene la forma:

```
{
    "username": ​"JuanManuel"​,
    "first_name": ​"Juan Manuel"​,
    "last_name": ​"Gonzalez"​,
    "password": ​"*"​,
    "contact": {
        "email": ​"juan@example.com"​,
        "phone": ​"+54 11 5555 5555" },
    "avatar": {
        "isUrl": ​true,
        "data": ​"http://www.google.com/" },
    "login_service": ​false​,
    "account_closed": ​false​,
    "date_created": ​"2022-05-09T22:16:05.458187"​,
    "date_updated": ​null
}
```
Las contraseñas de los usuarios se almacenan en la base de datos como un *​hash*​, generado mediante el uso de la biblioteca ​*passlib​* de Python.

Se destacan dos campos de uso del sistema, “login_service” y “account_closed”. El primero se define al registrar al usuario, y determina si debe utilizarse la combinación usuario/password o Sign In with Google para iniciar sesión. El valor de este campo no puede ser cambiado una vez registrado el usuario. En cuanto al segundo, los usuarios que dan de baja su cuenta pasarán a tener el “account_closed” en True, pero no son eliminados de la ​*collection*.​ Esta última acción no se puede deshacer.
