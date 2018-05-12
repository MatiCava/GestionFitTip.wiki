# Entrega 2
En esta entrega , ademas de agregarse nuevas features, se realizo un cambio en la arquitectura de la aplicacion. Se separaro el frontend en un cliente para los instructores (webapp - Angular 5) y otro para los alumnos (mobile - Ionic 3).
[Diagrama de arquitectura actualizado](https://github.com/MatiCava/GestionFitTip/wiki/Componentes-de-la-arquitectura)

## Nuevos casos de uso

## Confirmacion por mail
Un nuevo alumno se registra en la aplicación por primera vez llenando sus datos como describimos en la entrega 1 y le llega un mail a la cuenta de gmail que este ingresa con un mensaje de bievenida.
Un instructor ya logeado en la aplicación decide asignarle una nueva rutina a un alumno, a este le llegará un mail a su cuenta de gmail con un mensaje de que tiene una nueva rutina asignada.

## Grafico de mediciones
Un alumno desea ver su crecimiento luego de unas cuantas mediciones a lo largo de X tiempo, por lo que se loguea en la aplicación, va a la pestaña de mediciones y puede observar con una gráfica claramente su trayectoria en el gimnasio. Esto extiende el caso de uso en el que un alumno ve sus medidas, ya que es parte de la información que se muestra.

## Seguridad vía token
Si un usuario trata de ingresar a una pagina sin loguearse no se le permite. Cuando se loguea se genera un token que se le asigna, este es necesario para la autenticación. También se contempla el rol del usuario para permitirle, o no, acceder a ciertos recursos de la API.

![CasosDeUsoEntrega2](https://github.com/MatiCava/GestionFitTip/blob/master/doc/Caso_de_uso%20_Entrega2.png)