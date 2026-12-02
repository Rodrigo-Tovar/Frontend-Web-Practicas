# Practica 21

**¿Qué pieza de React Router corresponde a router-outlet, a routerLink y a routerLinkActive?**
Router-outlet es como el outlet de React, routerLink corresponde a link to y routerLinkActive es NavLink to.

**¿Por qué la ruta comodín () va al final y la ruta vacía necesita pathMatch: 'full'?**
Porque se verifica por el orden del arreglo, si está mal puesto cualquier ruta hace match y muestra 404. La ruta vacía ocupa full porque usa prefix por defecto y hace el match de izquierda a derecha. Pero como la ruta vacía es el prefijo de todas las demás poner full evita un ciclo infinito.

**¿Dónde vive el valor de un campo en un formulario reactivo y en qué se diferencia del useState de React?**
El valor vive en el mismo formulario, a diferencia del useState este maneja todos los campos como parte del mismo formulario, arma el objeto para enviarlo y checa los campos.

**¿Qué regresa un validador propio cuando el valor es válido y cuando no, y cómo se relaciona con hasError?**
Null si es válido, si no, regresa el objeto detallando los errores usando como llave el nombre de la función.

**¿Qué cambió en el servicio del catálogo y por qué ningún componente se enteró?**

Cambió la forma de obtener las clases ya que ahora se hace con una petición a la API por httpResource. No se enteraron los componentes por cómo el servicio del catálogo encapsula la petición.

**¿Por qué no hizo falta iniciar sesión para leer el catálogo?**
Porque es público.