Se cuenta con tres ​branches,​ uno para desarrollo local (develop), uno para quality assurance (qa) y otro para producción (master). Durante la fase de desarrollo, se *​pushean* los updates al branch de desarrollo. Al *mergear* los cambios de a qa o master, se ejecuta el pipeline de CI mediante travis, finalizando en un deploy en el ambiente correspondiente.

La estrategia para los cambios menores propuestos por algún integrante del equipo, es la de codificarla en un ​feature branch​ nuevo e integrarla a develop mediante *​pull requests*.​

La home del repositorio es (el branch por default es develop):

https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AuthServer

Su estructura es:

```
.
├── Dockerfile
├── LICENSE
├── Procfile
├── README.md
├── auth_server.pid
├── auth_server.py
├── auth_server_config.py
├── docker-compose.yml
├── docs
│   ├── CloudSync.AuthServer.v1.00.diagram.drawio.png
│   ├── CloudSync.AuthServer.v1.00.docker.diagram.drawio.png
│   └── icons
│       ├── logo-cs-dev.png
│       ├── logo-cs-dev.svg
│       ├── logo-cs-prod.png
│       ├── logo-cs-prod.svg
│       ├── logo-cs-qa.png
│       └── logo-cs-qa.svg
├── gunicorn_config.py
├── mongoinit
│   └── mongoinit.sh
├── openapi3_0
│   └── openapi3_0.json
├── requirements.txt
├── runtime.txt
├── setup.py
├── src
│   ├── __init__.py
│   ├── adminusers.py
│   ├── helpers.py
│   ├── home.py
│   ├── recovery.py
│   ├── requestlog.py
│   ├── sessions.py
│   ├── stats.py
│   ├── swagger_data.py
│   └── users.py
├── templates
│   ├── logo-cs-dev.b64
│   ├── logo-cs-prod.b64
│   ├── logo-cs-qa.b64
│   └── mailTemplate.html
└── tests
    ├── __init__.py
    ├── aux_functions.py
    ├── img
    │   ├── test_img_nok_dim.txt
    │   ├── test_img_nok_form.txt
    │   ├── test_img_nok_size.txt
    │   └── test_img_ok.txt
    ├── postman
    │   ├── AuthServer (DEV).postman_collection.json
    │   └── AuthServer (QA).postman_collection.json
    ├── test_adminusers.py
    ├── test_helpers.py
    ├── test_home.py
    ├── test_recovery.py
    ├── test_requestlog.py
    ├── test_sessions.py
    ├── test_stats.py
    ├── test_swagger_data.py
    └── test_users.py

9 directories, 53 files
```
