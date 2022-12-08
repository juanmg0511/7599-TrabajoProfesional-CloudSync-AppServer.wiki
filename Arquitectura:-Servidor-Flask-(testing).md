Para encarar el testing, se realizaron test unitarios y de integración mediante la biblioteca ​**unittest** de Python. Dichos test se pueden correr en el ambiente de desarrollo local, ya que están incluidos en el source del proyecto.

En el caso del AuthServer, se cuenta con 148 tests, que cubren la mayoría de la funcionalidad de todos los endpoints del servidor, considerando también algunos flujos completos. A modo de ejemplo de esto último, para testear la funcionalidad de cierre de sesión o ​logout​, se siguen los siguientes pasos:
1. Alta de usuario.
2. Creación de sesión o ​login.
3. Logout del usuario.

Adicionalmente, se construyó una *collection* de **Postman**, que permite probar en forma completa la funcionalidad del servidor. La misma puede descargarse del repositorio:

https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AuthServer/tree/develop/tests/postman
