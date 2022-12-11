Así como son guardados los registros de game progress, también es importante llegar un registro de los puntajes obtenidos por los jugadores. Para ello, el AppServer guarda los puntajes en forma de highscores.

Lógicamente, esta funcionalidad permite armar ránkings de todo tipo en la aplicación, y se permite más de un registro por usuario. Un highscore tiene la siguiente forma en la base de datos:

```
{
    "id": "63541a5ea863ecd618e75556",
    "username": "zsouthward7y",
    "achieved_level": 1,
    "difficulty_level": 3,
    "time_elapsed": "45:45:45.000",
    "gold_collected": 69301,
    "high_score": 41893537,
    "date_created": "2021-12-15T18:32:22.000000",
    "date_updated": "2022-09-20T01:07:52.000000"
}
```
