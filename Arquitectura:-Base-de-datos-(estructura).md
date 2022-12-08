La base de datos utilizada es MongoDB. El AuthServer utiliza en su versión deployada MongoDB Atlas para resolver el ​hosting de este componente. En ambos ambientes se utiliza la versión gratuita, denominada M0, que provee 512MB de almacenamiento con las siguientes limitaciones:

https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/

A pesar de que se trata de un motor NoSQL, se cuenta con 6 ​collections,​ distribuidas en dos bases de datos (una para los datos de la aplicación y otra para logs y estadísticas). Esto representa una collection para cada tipo de entidad que maneja el AuthServer.

Como se verá en profundidad en la sección de diseño, la única collection con documentos de distintos tipos es “RequestLog”, donde son guardados los eventos del servidor. Dado la limitación de ​storage impuesta por Atlas, dicha ​Collection tiene un ​cap de 250MB, ya que al tratarse de un log su tamaño puede ser muy grande.

Las ​Collections con ​cap funcionan como un buffer circular, por lo que de esta forma se asegura que el tamaño se mantenga acotado y los registros almacenados sean los más recientes.