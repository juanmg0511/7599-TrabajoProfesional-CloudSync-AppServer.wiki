Se presenta a continuación ejemplos para cada tipo de documento utilizado, se puede ver su definición en mayor profundidad consultando ​la documentación disponible en Swagger.

### User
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

Los usuarios que poseen “​**login_service​**” en true no utilizan el campo “​**password​**”.

### Adminuser
```
{
    "username": ​"JuanManuelAdmin"​,
    "first_name": ​"Juan Manuel"​,
    "last_name": ​"Gonzalez"​,
    "password": ​"*"​,
    "email": ​"juan@example.com"​,
    "account_closed": ​false​,
    "date_created": ​"2022-05-09T22:16:05.458187"​, 
    "date_updated": ​null
}
```

### Session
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

### Recovery
```
{
    "username": "juan0511",
    "email": "juan0511@yahoo.com",
    "recovery_key": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE2NzA1MzU3MDcsIm5iZiI6MTY3MDUzNTcwNywianRpIjoiNTg3Y2E4MzItM2FkNC00NjNlLTk0ZjMtNzdlZTQwMzExMjYyIiwiaWRlbnRpdHkiOiJqdWFuMDUxMSIsImZyZXNoIjpmYWxzZSwidHlwZSI6ImFjY2VzcyJ9.HcARYPrxHXYK_Ht-zO3gsDhMDY-nUUFAh8mR2IEHyR4",
    "expires": "2022-12-13T21:41:47.477520",
    "date_created": "2022-12-08T21:41:47.477543",
    "id": "63925a1b5b10abfe67fa8fec"
}
```

