# Practica 23

**¿Qué diferencia hay entre un signal y un Observable?**
Signal solo almacena un valor, observable va recibiendo varios a como van llegando y luego ve cuáles entregar.

**¿Qué problema evita switchMap y qué pasaría con mergeMap?**
switchMap cancela una petición cuando una nueva llega para evitar el problema de mostrar las peticiones expiradas. Con mergeMap se podrían mezclar las peticiones pasadas con las recientes.

**¿Qué pasa si se quita catchError y la API se apaga?**
El error puede afectar a las búsquedas haciendo que no funcionen las que lleguen después. catchError puede mostrar un mensaje de error y mantener activo el flujo para futuras búsquedas.