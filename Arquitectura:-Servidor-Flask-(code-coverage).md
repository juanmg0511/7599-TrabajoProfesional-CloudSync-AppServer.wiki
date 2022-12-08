La cobertura de código alcanzada por los tests es monitoreada mediante el uso de la herramienta **coverage​**. Para el AuthServer, se apunta a tener una cobertura mayor al 90%.

Un reporte típico de coverage tiene la forma:

```
Name                                       Stmts   Miss  Cover
--------------------------------------------------------------
/home/appuser/auth_server.py                 100      8    92%
/home/appuser/auth_server_config.py           92      2    98%
/home/appuser/src/__init__.py                  0      0   100%
/home/appuser/src/adminusers.py              315     46    85%
/home/appuser/src/helpers.py                 239     45    81%
/home/appuser/src/home.py                     29      4    86%
/home/appuser/src/recovery.py                220     38    83%
/home/appuser/src/requestlog.py              123     13    89%
/home/appuser/src/sessions.py                260     48    82%
/home/appuser/src/stats.py                   114     13    89%
/home/appuser/src/swagger_data.py             12      0   100%
/home/appuser/src/users.py                   405     60    85%
/home/appuser/tests/__init__.py                0      0   100%
/home/appuser/tests/aux_functions.py          34      0   100%
/home/appuser/tests/test_adminusers.py       175      1    99%
/home/appuser/tests/test_helpers.py           40      1    98%
/home/appuser/tests/test_home.py              29      1    97%
/home/appuser/tests/test_recovery.py         140      1    99%
/home/appuser/tests/test_requestlog.py        56      1    98%
/home/appuser/tests/test_sessions.py         160      1    99%
/home/appuser/tests/test_stats.py             27      1    96%
/home/appuser/tests/test_swagger_data.py      20      1    95%
/home/appuser/tests/test_users.py            240      1    99%
--------------------------------------------------------------
TOTAL                                       2830    286    90%
```

Dicha herramienta es utilizada tanto en forma local como en Travis. En este último caso, además, el informe de cobertura es posteado a ​***Coveralls***​, con el propósito de tener un seguimiento más detallado, para ambos ambientes ​deployados en la nube. Puede consultarse el estado de los últimos ​builds​ en la siguiente URL:

https://coveralls.io/github/juanmg0511/7599-TrabajoProfesional-CloudSync-AuthServer
