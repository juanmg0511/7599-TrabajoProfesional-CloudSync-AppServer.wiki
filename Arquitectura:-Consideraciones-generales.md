A grandes rasgos, la arquitectura del AuthServer puede resumirse mediante el siguiente esquema:

![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AuthServer/blob/develop/docs/CloudSync.AuthServer.v1.00.diagram.drawio.png "Esquema arquitectura AuthServer")

Se cuenta con 2 _​deploy_ en la nube de Heroku, uno para staging y otro con fines productivos. Las URL de ambos son:

__PR:__ https://fiuba-pr-7599-cs-auth-server.herokuapp.com/   
__QA:__ https://fiuba-qa-7599-cs-auth-server.herokuapp.com/

El AuthServer está compuesto por un front-end que consiste en una aplicación __​Flask__ corriendo sobre __​Gunicorn__​, proveyendo una serie de servicios de manejo de perfiles y autenticación, así como también como algunos adicionales. Si bien se ahondará sobre estas capacidades en la sección de diseño de este documento, el gráfico sirve para tener un pantallazo del diseño del servidor.

La base de datos es del tipo Mongo DB, y se encuentra hosteada en MongoDB Atlas.
