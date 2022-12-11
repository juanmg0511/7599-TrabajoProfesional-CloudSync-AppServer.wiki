Se cuenta con tres ​branches,​ uno para desarrollo local (develop), uno para quality assurance (qa) y otro para producción (master). Durante la fase de desarrollo, se *​pushean* los updates al branch de desarrollo. Al *mergear* los cambios de a qa o master, se ejecuta el pipeline de CI mediante travis, finalizando en un deploy en el ambiente correspondiente.

La estrategia para los cambios menores propuestos por algún integrante del equipo, es la de codificarla en un ​feature branch​ nuevo e integrarla a develop mediante *​pull requests*.​

La home del repositorio es (el branch por default es develop):

https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AppServer

Su estructura es:

```
.
├── Dockerfile
├── LICENSE
├── Procfile
├── README.md
├── app_server.pid
├── app_server.py
├── app_server_config.py
├── docker-compose.yml
├── docs
│   ├── CloudSync.AppServer.v1.00.diagram.drawio.png
│   └── CloudSync.AppServer.v1.00.docker.diagram.drawio.png
├── gunicorn_config.py
├── mongoinit
│   └── mongoinit.sh
├── openapi3_0
│   ├── openapi3_0.json
│   └── openapi3_0.yaml
├── requirements.txt
├── runtime.txt
├── setup.py
├── src
│   ├── __init__.py
│   ├── authserver_client.py
│   ├── authserver_relay.py
│   ├── game_progress.py
│   ├── helpers.py
│   ├── high_scores.py
│   ├── home.py
│   ├── requestlog.py
│   ├── stats.py
│   └── swagger_data.py
└── tests
    ├── __init__.py
    ├── aux_functions.py
    ├── postman
    │   ├── AppServer (DEV).postman_collection.json
    │   └── AppServer (QA).postman_collection.json
    ├── test_authserver_relay.py
    ├── test_game_progress.py
    ├── test_helpers.py
    ├── test_high_scores.py
    ├── test_home.py
    ├── test_requestlog.py
    ├── test_stats.py
    └── test_swagger_data.py

6 directories, 39 files
```
