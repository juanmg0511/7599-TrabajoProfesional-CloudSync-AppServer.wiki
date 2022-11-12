Para poder comenzar, se necesitará navegar al repositorio de GitHub donde se encuentra disponible el código fuente: https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AuthServer


Los requisitos previos para el ​**deploy**​ son los siguientes:
1. Contar con Docker instalado en el equipo:
    1. Docker engine v19.03.08 o superior.
    2. Compose v1.25.5 o superior.
    3. No es necesario estar registrado en Docker.
2. Acceso a un servidor SMTP, si se desea habilitar la funcionalidad de envío de correos.
3. Un set de “Oauth Credentials” para Web Application de Google, si se desea utilizar la funcionalidad de ​Login with Google.​
4. Si se desean hacer pruebas, deberá contarse con un cliente REST como Postman, Advanced Rest Client (ARC), o alguna otra forma de realizar ​requests​ sobre el servidor.

**Nota​**: no existe un requerimiento fuerte de hardware o de sistema operativo, estos se ven
satisfechos junto a Docker.


Los requisitos para generar los ​**distributables**​ mediante ​setuptools​ son:
1. Python v3.7.7 o superior.
2. Setuptools v47.1.1 o superior.

**Nota**​: no existe un requerimiento fuerte de hardware o de sistema operativo, alcanza con poder ejecutar scripts de Python en el equipo en el que se desee realizar la operación.
