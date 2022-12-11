Dado que el AppServer actúa como *frontend* del servicio de sincronización, es necesaria su comunicación con todos los demás componentes de la solución. A grandes rasgos, la arquitectura de FIUBA CloudSync puede representarse como se muestra en el siguiente diagrama:

![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AppServer/blob/develop/docs/CloudSync.General.v1.00.diagram.drawio.png "Esquema arquitectura FIUBA CloudSync")

Como puede observarse, tanto los jugadores, desde las aplicaciones clientes, como los administradores desde la web de administración, se comunican con el AppServer en forma directa. Sin embargo, esta situación no se da para el AuthServer: en este caso los mencionados actores lo hacen *a través* del AppServer, mientras que el propio AppServer lo hace en forma directa para la implementación de las funcionalidades que así lo requieran.

Para resolver esta problemática, se diseñó un *relay* de AuthServer en el AppServer. Esta funcionalidad se encarga de exponer los endpoints del AuthServer en el AppServer, hacer los requests mediante y *forwardear* las respuestas a los clientes. En caso de que el AuthServer no pueda ser contactado, se devolverá un error 503.

Para poder hacer los llamados, el relay utiliza una clase especialmente diseñada para este propósito, AuthAPIClient, que se vale de la biblioteca *requests* de Python para cumplir su función.
