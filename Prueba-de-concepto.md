Para esta prueba de concepto se agregaron las siguientes funcionalidades:
* Logeo simplificado de usuarios:
Se implementó una versión simple de logeo para manejar los roles de los usuarios. Ésto es solo una comprobación de usuario-contraseña para obtener el rol del usuario logeado.

* Un usuario Instructor puede ver a todos los alumnos registrado en el sistema y acceder a su información.

* Un usuario Instructor puede agregar un nuevo alumno al sistema:
Se implementó la página de registro de alumnos al cual puede acceder un usuario con el rol instructor para crear un nuevo usuario alumno y registrarlo en el sistema.

* Un usuario Instructor puede ver y editar la tabla de mediciones de un alumno:
Un Instructor puede ver la tabla de medicion de un alumno y agregar una nueva medicion.

* Un usuario Alumno puede ver su informacion personal, medidas y rutinas asignadas.

## Diagrama del caso en el cual un Usuario Instructor agrega a un nuevo Alumno

![arquitecturaCaso](https://github.com/MatiCava/GestionFitTip/blob/master/doc/Arquitectura.png)

## Diagrama arquitectura
![diagramaBack](https://github.com/MatiCava/GestionFitTip/blob/master/doc/Diagrama%20Backend.png)
![diagramaFront](https://github.com/MatiCava/GestionFitTip/blob/master/doc/Frontend%20diagrama.png)