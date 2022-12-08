El AuthServer disponibiliza sus servicios a través de una API RESTful. Para diseñarla, se tomó como premisa hacerla lo más simple posible. De esta forma, por ejemplo, no existe un endpoint /logout para realizar un cierre de sesión, sino que debe hacerse un DELETE de /session/<token>.

De esta forma, se logra condensar prácticamente todas las operaciones vinculadas a una entidad en un endpoint del mismo nombre.

Por otro lado, se diseñó una respuesta JSON unificada y consistente para errores y mensajes entre todos los endpoints, a fin de facilitar su interpretación. Respuestas que devuelven el mismo código HTTP (como por ejemplo 401) diferencian su origen utilizando códigos de error distintos, a fin de poder identificarlo fácilmente. Una operación exitosa tendrá código 0, mientras que los códigos menores a 0 indicarán una situación anómala o un error.

Los endpoints disponibles que proveen los servicios básicos son:

| Path | Verbo | Servicio |
| --- | --- | --- |
| aaa | aaa | aaa |

Finalmente, los path que incluyen ‘api’ se encuentran protegidos por una API key, es decir que para operar con ellos debe proporcionarse dicha clave en un header especial, X-ClientID. Si la clave es erronea o no está presente, el servidor devuelve un error HTTP 401, es decir NOT_AUTHORIZED.