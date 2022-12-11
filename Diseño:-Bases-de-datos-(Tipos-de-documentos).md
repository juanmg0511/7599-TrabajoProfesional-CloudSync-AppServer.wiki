Se presenta a continuación ejemplos para cada tipo de documento utilizado, se puede ver su definición en mayor profundidad consultando ​la documentación disponible en Swagger.

### Gameprogress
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

### Highscore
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

### RequestLog:Request
```
{
    "_id": "6396279687cc14e9c665e664",
    "log_type": "request",
    "request_date": "2022-12-11T18:55:18.540924",
    "request_id": "*",
    "remote_ip": "181.84.175.177",
    "host": "fiuba-qa-7599-cs-app-server.herokuapp.com",
    "api_version": "v1",
    "method": "GET",
    "path": "/api/v1/gameprogress",
    "user_name": "cloudsyncgod",
    "user_role": "admin",
    "session_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE2NzA3ODQ4MTEsIm5iZiI6MTY3MDc4NDgxMSwianRpIjoiNDYyY2M0OTAtNjM5Ni00ZDIxLTllNzMtZDNlOTczY2Q5ZWU0IiwiaWRlbnRpdHkiOiJjbG91ZHN5bmNnb2QiLCJmcmVzaCI6ZmFsc2UsInR5cGUiOiJhY2Nlc3MifQ.rLS0Q1YwsCtAnbb6f1h4wlF5Wb-a53ZMOpPJOjBPeoo",
    "duration": "3.071008",
    "headers": {
        "Host": "fiuba-qa-7599-cs-app-server.herokuapp.com",
        "Connection": "close",
        "X-Auth-Token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE2NzA3ODQ4MTEsIm5iZiI6MTY3MDc4NDgxMSwianRpIjoiNDYyY2M0OTAtNjM5Ni00ZDIxLTllNzMtZDNlOTczY2Q5ZWU0IiwiaWRlbnRpdHkiOiJjbG91ZHN5bmNnb2QiLCJmcmVzaCI6ZmFsc2UsInR5cGUiOiJhY2Nlc3MifQ.rLS0Q1YwsCtAnbb6f1h4wlF5Wb-a53ZMOpPJOjBPeoo",
        "User-Agent": "PostmanRuntime/7.29.2",
        "Accept": "*/*",
        "Cache-Control": "no-cache",
        "Postman-Token": "0bd0942d-306c-4d0c-81d0-ca52b615352e",
        "Accept-Encoding": "gzip, deflate, br",
        "X-Request-Id": "*",
        "X-Forwarded-For": "181.84.175.177",
        "X-Forwarded-Proto": "https",
        "X-Forwarded-Port": "443",
        "Via": "1.1 vegur",
        "Connect-Time": "0",
        "X-Request-Start": "1670784915466",
        "Total-Route-Time": "0"
    },
    "args": {
        "start": "0",
        "limit": "0",
        "sort_column": "username",
        "sort_order": "-1"
    },
    "data": {},
    "response_status": "200 OK"
}
```

Como se observa, en caso de haber valores sensibles en los request, como "**X-Client-Id**" y "**password**", estos son *maskeados* antes de logearlos.

### RequestLog:Task
```
{
    "_id": ​"5edad3171bb9b9aef97f9c3f"​,
    "log_type": ​"task"​,
    "request_date": ​"2022-06-05T23:19:51.353960"​,
    "task_type": ​"prune old stats records"​,
    "api_version": ​"v1"​,
    "pruned_stats": ​0
}
```

### Stats
```
{
    "request_date:": "2022-12-11T18:53:39.146788",
    "registered_higshscores": 1000,
    "registered_game_progress": 501,
    "daily_stats": [
        {
            "_id": {
                "$oid": "6395db426e97f336b9d7e005"
            },
            "date": "2022-12-08",
            "game_progress_deleted": 0,
            "game_progress_saved": 0,
            "game_progress_updated": 0,
            "highscores_deleted": 0,
            "highscores_new": 0,
            "requests_auth_api": 11,
            "requests_error_400": 0,
            "requests_error_401": 1,
            "requests_error_404": 2,
            "requests_error_405": 0,
            "requests_error_500": 0,
            "requests_error_503": 0,
            "requests_game_progress": 2,
            "requests_highscores": 0,
            "requests_number": 44,
            "requests_per_minute": 0.030555555555555555,
            "response_time_avg": 9.5092775,
            "response_time_max": 18.786035,
            "response_time_min": 0.23252
        },
        ...
        {
            "_id": {
                "$oid": "6395db426e97f336b9d7e005"
            },
            "date": "2022-10-25",
            "game_progress_deleted": 0,
            "game_progress_saved": 0,
            "game_progress_updated": 0,
            "highscores_deleted": 0,
            "highscores_new": 0,
            "requests_auth_api": 11,
            "requests_error_400": 0,
            "requests_error_401": 1,
            "requests_error_404": 2,
            "requests_error_405": 0,
            "requests_error_500": 0,
            "requests_error_503": 0,
            "requests_game_progress": 2,
            "requests_highscores": 0,
            "requests_number": 44,
            "requests_per_minute": 0.030555555555555555,
            "response_time_avg": 9.5092775,
            "response_time_max": 18.786035,
            "response_time_min": 0.23252
        }
    ]
}
```
