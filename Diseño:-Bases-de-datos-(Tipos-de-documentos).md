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

### RequestLog:Request
```
{
    "_id": "63924e5e5b10abfe67fa8fe8",
    "log_type": "request",
    "request_date": "2022-12-08T20:51:42.952862",
    "request_id": "40a890cb-111b-4c29-838f-e0e40fc1b4d4",
    "remote_ip": "181.84.174.15",
    "host": "fiuba-qa-7599-cs-auth-server.herokuapp.com",
    "api_version": "v1",
    "method": "POST",
    "path": "/api/v1/sessions",
    "duration": "1.273995",
    "headers": {
        "Host": "fiuba-qa-7599-cs-auth-server.herokuapp.com",
        "Connection": "close",
        "X-Client-Id": "*",
        "Content-Type": "application/json",
        "User-Agent": "PostmanRuntime/7.29.2",
        "Accept": "*/*",
        "Cache-Control": "no-cache",
        "Postman-Token": "4cfa934e-d49a-4395-a8e9-eae506eba53e",
        "Accept-Encoding": "gzip, deflate, br",
        "X-Request-Id": "40a890cb-111b-4c29-838f-e0e40fc1b4d4",
        "X-Forwarded-For": "181.84.174.15",
        "X-Forwarded-Proto": "https",
        "X-Forwarded-Port": "443",
        "Via": "1.1 vegur",
        "Connect-Time": "0",
        "X-Request-Start": "1670532701677",
        "Total-Route-Time": "0",
        "Content-Length": "61"
    },
    "args": {},
    "data": {
        "username": "juan0511",
        "password": "*"
    },
    "response_status": "201 CREATED"
}
```

Como se observa, en caso de haber valores sensibles en los request, como "**X-Client-Id**" y "**password**", estos son *maskeados* antes de logearlos.

### RequestLog:Mail
```
{
    "_id": ​"5ed9341f3531938e30928e32"​,
    "log_type": ​"mail"​,
    "request_date": ​"2022-06-04T17:49:19.289279"​,
    "request_id": ​"2702e2c2-dcea-4b01-b50b-3992f1e1930b"​,
    "api_version": ​"v1"​,
    "username": ​"juan0511@yahoo.com"​,
    "email": ​"juan0511@yahoo.com"​,
    "recovery_key": ​"b6609e04-a68b-11ea-98ba-4627c31bbba5"​,
    "mail_status": ​"Mail dispatched successfully."​,
    "exception_message": ​null
}
```

### RequestLog:Task
```
{
    "_id": ​"5edad3171bb9b9aef97f9c3f"​,
    "log_type": ​"task"​,
    "request_date": ​"2022-06-05T23:19:51.353960"​,
    "task_type": ​"prune expired sessions"​,
    "api_version": ​"v1"​,
    "pruned_sessions": ​0
}
```

### Stats
```
{
    "request_date:": "2022-12-08T21:11:36.261975",
    "registered_users": 1000,
    "registered_users_login_service": 274,
    "registered_users_active": 248,
    "registered_users_closed": 478,
    "registered_adminusers": 5,
    "registered_adminusers_active": 5,
    "registered_adminusers_closed": 0,
    "active_sessions": 1,
    "active_recovery": 0,
    "daily_stats": [
        {
            "_id": {
                "$oid": "6391db3fa3e1beb0e278a406"
            },
            "date": "2022-12-08",
            "recovery_requests": 0,
            "requests_adminusers": 3,
            "requests_error_400": 0,
            "requests_error_401": 7,
            "requests_error_404": 0,
            "requests_error_405": 0,
            "requests_error_500": 0,
            "requests_error_503": 0,
            "requests_number": 36,
            "requests_per_minute": 0.025,
            "requests_recovery": 0,
            "requests_sessions": 16,
            "requests_users": 1,
            "response_time_avg": 1.5739500000000002,
            "response_time_max": 2.916091,
            "response_time_min": 0.231809,
            "sessions_closed": 1,
            "sessions_opened": 2,
            "users_deleted": 0,
            "users_new": 0
        },
        ...
        {
            "_id": {
                "$oid": "63580b0984a85d2c4d5ab437"
            },
            "date": "2022-10-25",
            "recovery_requests": 0,
            "requests_adminusers": 0,
            "requests_error_400": 0,
            "requests_error_401": 0,
            "requests_error_404": 0,
            "requests_error_405": 0,
            "requests_error_500": 0,
            "requests_error_503": 0,
            "requests_number": 20,
            "requests_per_minute": 0.013888888888888888,
            "requests_recovery": 0,
            "requests_sessions": 15,
            "requests_users": 0,
            "response_time_avg": 2.1040985,
            "response_time_max": 3.627243,
            "response_time_min": 0.580954,
            "sessions_closed": 0,
            "sessions_opened": 2,
            "users_deleted": 0,
            "users_new": 0
        }
    ]
}
```
