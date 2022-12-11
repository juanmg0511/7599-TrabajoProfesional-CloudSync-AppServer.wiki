Tomando como inspiración el log de eventos del punto anterior, se construyó un servicio que recopila y provee estadísticas de uso y actividad del AppServer. Al finalizar cada request, se actualiza una serie de estadísticas en un registro especial correspondiente al día en curso, guardándose la cantidad de días configurados mediante la variable de entorno **STATS_DAYS_TO_KEEP**.

La información entregada está compuesta de un ​snapshot de la situación de las cuentas del servidor a la hora de hacer el pedido, más un array de estadísticas, compuesto de un registro.

La información reportada es, vista mediante un ejemplo:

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

Estos datos pueden utilizarse, por ejemplo, para consultar la cantidad de usuarios registrados, o graficar la evolución de los parámetros reportados en un intervalo dado de tiempo.
