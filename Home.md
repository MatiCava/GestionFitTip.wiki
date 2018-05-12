# GestionFit
<img src="https://github.com/MatiCava/GestionFitTip/blob/master/gestionFitApp/src/assets/imgs/icon.png" height=200 width=200>

## ¿Qué es?
**GestionFit** es una aplicación destinada para instructores/docentes y alumnos de actividades relacionadas a la Educación Física. Una manera sencilla de gestionar rutinas y realizar seguimiento a los alumnos.

## Motivación
La motivación de **GestionFit** surge debido a la problemática que nos comentó nuestro cliente (Instructor de Pilates) con respecto a la falta de organización y papeleo excesivo generado por los gimnasios en los cuales da clases. Esto genero una motivación para facilitar estas tareas a través de un recurso moderno y más eficiente.

## Objetivo
Nuestro objetivo es proporcionar herramientas para el fácil manejo de tareas básicas en un gimnasio. También proveer herramientas a los alumnos para tener un fácil acceso a sus rutinas, medidas, seguimientos, etc.

## Stack tecnológico
- Postgresql
- Hibernate
- Java 8
- Spring Boot
- Ionic 3
- Angular 5

## Alcance
Las funcionalidades mínimas a implementar para el “core” de la aplicación son:
* ABM de alumnos.
* Agregar medidas a alumnos.
* Guardar ejercicios y crear rutinas.
* Asignar rutinas a alumnos.
* Controlar asistencia de alumnos.
* Notificaciones por mail a alumnos.
* Integración con redes sociales para difusión de promociones del gimnasio.

## Circuito general
**Instructor**
* Un nuevo alumno quiere empezar en el gimnasio y el instructor lo registra en la aplicación con los siguientes datos: usuario, contraseña, mail, nombre y apellido, cumpleaños, teléfono, peso, observaciones, objetivo y patologías.
* Una vez inscrito el alumno, el instructor desea agregar las medidas de su pecho, cintura, brazos, abdomen, glúteo, muslo y pantorrilla. Así puede llevar un progreso del mismo.
* Luego el instructor desea asignarle una rutina al alumno para que pueda empezar a ejercitarse.

**Alumno**
* El alumno una vez registrado por el instructor puede ver su información personal, sus mediciones y sus rutinas con los ejercicios que le corresponden.