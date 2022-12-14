Si bien es el AuthServer el encargado de gestionar la creación y verificación en última instancia de las sesiones en la plataforma, el AppServer cumple un rol fundamental en su implementación y uso, dada su condición de *frontend* de cara a los clientes. De esta manera, será el AppServer el responsable de entregar los *session token* a los clientes (tanto el juego como la web de administración) y de recibir todas las operaciones relativas al manejo de sesiones.

En la imagen de abajo se puede ver una representación del proceso de *login* exitoso. En este caso, dado que se trata de un endpoint abierto, es decir sin seguridad, el AppServer simplemente hace de *relay* entre el cliente y el AuthServer:

![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AppServer/blob/develop/docs/CloudSync.AppServer.Flows.v1.00.diagram-Flow.login-exitoso.drawio.png "Flow login exitoso")

Dado que el AuthServer se encuentra protegido mediante una API Key, pero en realidad de cara a los consumidores se cuenta con un esquema de seguridad mucho más complejo, el AppServer tiene como responsabilidad adicional implementar el esquema de seguridad, validar las sesiones contra el AuthServer y verificar el nivel de permisos de los usuarios en cada llamada.

En la imagen de abajo se tiene una representación gráfica de este último caso, para una consulta realizada sobre un endpoint protegido, con resultado exitoso:

![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AppServer/blob/develop/docs/CloudSync.AppServer.Flows.v1.00.diagram-Flow.endpoint.protegido-exitoso.drawio.png "Flow request endpoint protegido exitoso")

Como se aclara en el gráfico, la necesidad de volver a comunicarse con el AuthServer luego del chequeo de permisos dependerá de dónde se encuentre la implementación de la operación pedida por el cliente.
