# Practica 22

**Si el formulario ya valida, ¿por qué también valida el servidor?**
Porque el servidor se encarga de las validaciones reales porque no podemos confiar en que los datos siempre llegan desde el front directamente.

**¿Por qué httpResource para leer y HttpClient para crear, editar y eliminar?**
Para separar los tipos de operaciones ya que leer no modifica estdo y crear, editar y eliminar si lo hacen.

**¿Qué pasa si se olvida el subscribe()?**
No se envía la petición.

**¿A qué pieza de React corresponden las rutas hijas (children), el interceptor y el guardia?**
A la Ruta Protegida.

**¿Cuándo se ejecuta el guardia y por qué salir() tiene que navegar al login?**
Se ejecuta al cambiar de ruta, salir navega al login porque la función remueve el token expirado, si se sigue navegando solo regresaría 401

**¿Cómo decide un mismo formulario, con dos rutas, si manda POST o PATCH?**
El formulario verifica la si hay un id en la url como parámetro, si la hay manda patch y si no, manda un post.

**¿Por qué el estado del formulario no se puede observar con un computed()?**
Porque no es un signal.

**¿Qué diferencia hay entre canActivate y canDeactivate, y qué casos no cubre la guarda de salida?**
canActivate ve si se puede entrar a una página, canDeactivate ve si puede salir de una página. No cubre el cerrar la pestaña ni recargar la página.