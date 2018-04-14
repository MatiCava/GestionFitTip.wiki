[Presentacion ppt](https://docs.google.com/presentation/d/1225nIZyBY_szsmK_DnueTSaaaDF6vpFYrXwPrkSZhsE/)

Para esta prueba de concepto se agregaron las siguientes funcionalidades:
* Logeo simplificado de usuarios:
Se implementó una versión simple de logeo para manejar los roles de los usuarios. Ésto es solo una comprobación de usuario-contraseña para obtener el rol del usuario logeado.

* Un usuario Instructor puede ver a todos los alumnos registrado en el sistema y acceder a su información.

* Un usuario Instructor puede agregar un nuevo alumno al sistema:
Se implementó la página de registro de alumnos al cual puede acceder un usuario con el rol instructor para crear un nuevo usuario alumno y registrarlo en el sistema.

* Un usuario Instructor puede ver y editar la tabla de mediciones de un alumno:
Un Instructor puede ver la tabla de medición de un alumno y agregar una nueva medición.

* Un usuario Alumno puede ver su informacion personal, medidas y rutinas asignadas.

## Diagrama de la arquitectura en el caso de un instructor que agrega medidas a un alumno

1. El instructor se loguea en el sistema e ingresa a la tabla de medidas del alumno deseado.
Completa el formulario con las medidas y guarda los cambios
2. El componente nuevaMedicion de angular crea el objeto medición y se lo pasa al provider userProvider. Este realiza una request http del tipo PUT al servidor.
3. El controller UserController del servidor recibe la request con el objeto medición.
4. El servicio UserService realiza la búsqueda del usuario al cual se le agrega la nueva medición y si lo encuentra realiza el update.
5. El DAO UserDAO realiza el método update() en la base de datos.
6. El instructor es redirigido a la vista de la tabla de mediciones del alumno ya actualizada.


![arquitecturaCaso](https://github.com/MatiCava/GestionFitTip/blob/master/doc/Arquitectura.png)
