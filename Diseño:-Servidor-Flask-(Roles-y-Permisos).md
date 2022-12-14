El AppServer tiene como responsabilidad implementar el esquema de seguridad de la plataforma de cara a los clientes, validar las sesiones contra el AuthServer y verificar el nivel de permisos de los usuarios en cada llamada.

### Puntos de entrada

Si bien se cuenta con un esquema que implementa *session tokens* para proteger los endpoints, existen cuatro endpoints de la API que no tienen protección, y se consideran **puntos de entrada**:

| Path | Verbo | Seguridad | Implementación | Servicio |
| --- | --- | --- | --- | --- |
| /api/v1/users | POST | Abierto. | AuthServer. | Registro. |
| /api/v1/sessions | POST | Abierto. | AuthServer. | Inicio de sesión. |
| /api/v1/recovery | POST | Abierto. | AuthServer. | Pedido de recuperación de contraseña. |
| /api/v1/recovery/\<username> | POST | Abierto. | AuthServer. | Reseteo de contraseña. |

Por medio de estos endpoints se pueden realizar las operaciones que no requieren identificación por parte del usuario, como el registro de un nuevo usuario, el inicio de sesión y la funcionalidad de recuperación de contraseña. Será responsabilidad de la infraestructura y la configuración del despliegue proteger estos puntos de entrada.

### Roles

Existen en la plataforma dos tipos de roles:

| Rol | Descripción |
| --- | --- |
| Usuario | Usuario normal de la plataforma, un jugador. |
| Administrador | Usuario administrador. |

Estos roles se asignan en la sesión, bajo la property **role**, y permiten identificar al usuario no solamente en términos de su username, si no también de la capacidad con la que está operando en el sistema.

### Niveles de Permisos

Adicionalmente a los roles descriptos anteriormente, existen cuatro niveles de permisos que permiten un control mas fino sobre la seguridad a aplicar en cada endpoint. Se describen en la siguiente tabla:

| Nivel de permisos | Descripción |
| --- | --- |
| Abierto | El endpoint no tiene seguridad, utilizado para los puntos de entrada. |
| Token válido | Se requiere un token válido (no importa el perfil) para poder utilizar este endpoint. |
| Mismo usuario | Sólo el usuario del path de consulta (o un admin) puede utilizar este endpoint. |
| Misma sesión | Sólo el usuario dueño de la sesión de la consulta (o un admin) puede utilizar este endpoint. |
| Administrador | Sólo los usuarios administradores podrán utilizar los servicios de estos endpoints. |

El nivel de **Administrador** tiene todas las capacidades de los niveles más restrictivos. Adicionalmente:
- El nivel de **token válido** se utiliza para endpoints que cualquier usuario *logueado* pueda consumir, como por ejemplo los listados de highscores, que son considerados públicos.
- El nivel de **mismo usuario** sólo permite ejecutar la acción si el registro a afectar está vinculado al usuario *logueado*, como por ejemplo la edición del perfil, el guardado de un game progress o el cambio de la contraseña. Es decir, agrega granularidad a las operaciones que podría realizar el rol de user.
- El nivel de **misma sesión** funciona en forma similar al caso anterior, pero solamente permite ejecutar el endpoint si la sesión sobre la que se quiere accionar es la sesión que está haciendo el request. Esto se utiliza en dos casos particulares, el chequeo de sesión y el cierre de sesión o logout.

### Implementación

X