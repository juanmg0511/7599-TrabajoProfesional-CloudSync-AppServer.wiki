La cobertura de código alcanzada por los tests es monitoreada mediante el uso de la herramienta **coverage​**. Para el AppServer, se apunta a tener una cobertura mayor al 90%.

Un reporte típico de coverage tiene la forma:

```
Name                                           Stmts   Miss  Cover
------------------------------------------------------------------
/home/appuser/app_server.py                       98      6    94%
/home/appuser/app_server_config.py                54      1    98%
/home/appuser/src/__init__.py                      0      0   100%
/home/appuser/src/authserver_client.py            99      1    99%
/home/appuser/src/authserver_relay.py            312     90    71%
/home/appuser/src/game_progress.py               276     46    83%
/home/appuser/src/helpers.py                     157     17    89%
/home/appuser/src/high_scores.py                 346     46    87%
/home/appuser/src/home.py                         29      4    86%
/home/appuser/src/requestlog.py                  124     16    87%
/home/appuser/src/stats.py                       114     12    89%
/home/appuser/src/swagger_data.py                 15      0   100%
/home/appuser/tests/__init__.py                    0      0   100%
/home/appuser/tests/aux_functions.py              39      0   100%
/home/appuser/tests/test_authserver_relay.py     272      1    99%
/home/appuser/tests/test_game_progress.py        201      1    99%
/home/appuser/tests/test_helpers.py               25      1    96%
/home/appuser/tests/test_high_scores.py          204      1    99%
/home/appuser/tests/test_home.py                  29      1    97%
/home/appuser/tests/test_requestlog.py            76      1    99%
/home/appuser/tests/test_stats.py                 32      1    97%
/home/appuser/tests/test_swagger_data.py          20      1    95%
------------------------------------------------------------------
TOTAL                                           2522    247    90%
```

Dicha herramienta es utilizada tanto en forma local como en Travis. En este último caso, además, el informe de cobertura es posteado a ​***Coveralls***​, con el propósito de tener un seguimiento más detallado, para ambos ambientes ​deployados en la nube. Puede consultarse el estado de los últimos ​builds​ en la siguiente URL:

https://coveralls.io/github/juanmg0511/7599-TrabajoProfesional-CloudSync-AppServer
