Tomando como inspiración el log de eventos del punto anterior, se construyó un servicio que recopila y provee estadísticas de uso y actividad del AuthServer. Al finalizar cada request, se actualiza una serie de estadísticas en un registro especial correspondiente al día en curso, guardándose la cantidad de días configurados mediante la variable de entorno **STATS_DAYS_TO_KEEP**.

La información entregada está compuesta de un ​snapshot de la situación de las cuentas del servidor a la hora de hacer el pedido, más un array de estadísticas, compuesto de un registro.

La información reportada es, vista mediante un ejemplo:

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

Estos datos pueden utilizarse, por ejemplo, para consultar la cantidad de usuarios registrados, o graficar la evolución de los parámetros reportados en un intervalo dado de tiempo.

Los detalles de su funcionamiento se encuentran descritos en la documentación disponible en Swagger.