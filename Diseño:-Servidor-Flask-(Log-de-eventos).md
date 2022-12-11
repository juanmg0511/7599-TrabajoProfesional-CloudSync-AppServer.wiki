Así como se cuenta con un completo log de aplicación, se creó además un log de eventos, que guarda información de 2 tipos de eventos en la base de datos:
- Requests a la API.
- Ejecución de tareas programadas.

Estos registros permiten hacer un seguimiento detallado de los eventos que sucedieron en el servidor. Se dispone asimismo de un endpoint especial para su consumo:  
`/api/v1/requestlog`

Asimismo, dado que el AppServer es el _frontend_ de toda la API, se incluye otro endpoint, de similares características, pero para consultar los eventos del AuthServer:  
`/api/v1/requestlogauthserver`

Este log debe solicitarse en un rango de fechas (el mínimo es un día), y se incluye como extra un parámetro para filtrar los resultados mediante un ​query,​ que permite acotar los resultados a un valor determinado. La idea de esta funcionalidad es hacer búsquedas muy específicas, no proveer una API de búsqueda de registros, por lo que su implementación es muy acotada.

Los detalles de su funcionamiento se encuentran descritos en la documentación disponible en Swagger.
