Para encarar el testing, se realizaron test unitarios y de integración mediante la biblioteca ​**unittest** de Python. Dichos test se pueden correr en el ambiente de desarrollo local, ya que están incluidos en el source del proyecto.

En el caso del AppServer, se cuenta con 104 tests, que cubren la mayoría de la funcionalidad de todos los endpoints del servidor, considerando también algunos flujos completos. En este caso, dado que el servidor interactúa con el AuthServer, fue necesario _mockear_ este último, mediante el uso de _mock_, presente en la biblioteca _unittest_ de Python.

Adicionalmente, se construyó una *collection* de **Postman**, que permite probar en forma completa la funcionalidad del servidor. La misma puede descargarse del repositorio:

https://github.com/juanmg0511/7599-TrabajoProfesional-CloudSync-AppServer/tree/develop/tests/postman
