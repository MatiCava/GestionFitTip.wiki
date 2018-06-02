# Arquitectura de la aplicación
* Para el frontend de los estudiantes utilizamos **Ionic framework**. Esto nos premite crear una interfaz mobile para android/iOS/Windows de una manera sencilla.
* Para el frontend de los instructores utilizamos **Angular 5**.
* Para el frontend desktop ,utilizado en el establecimiento para realizar control de asistencia mediante llaveros/tarjetas rfid, utilizamos **Electronjs** junto con Angular5 para el contenido de las ventanas.
* Ionic utiliza **Apache Cordova** y **Angular**. Por lo tanto, cada vista tiene su componente de angular y su html con elementos que provee ionic.
* Para el ruteo utilizamos los componentes NavController y IonicPage, propias de Ionic. En Angular definimos rutas a cada componente para luego navegar por ellas.
* Para la comunicación con el servidor contamos con dos servicios principales ( llamados providers en ionic) que realizan las request al servidor.En Angular utilizamos services.
* Para la creación de la API Rest usamos **Spring Boot**. Utilizamos los Controllers de Usuario y Rutina para resolver la mayoría de las request.
* Para el control de la seguridad de la API utilizamos Spring security y JWT para la creación de tokens.
Contamos con servicios implementados con **Spring** para las transacciones.
* Para la base de datos utilizamos una base relacional en **Postgresql**.
* Por último para la interacción con la base de datos utilizamos **Hibernate**. Las clases principales tienen sus respectivos DAOs.


# Diagrama arquitectura
![diagramaBack](https://github.com/MatiCava/GestionFitTip/blob/master/doc/Diagrama%20Backend.png)
![diagramaFrontWeb](https://github.com/MatiCava/GestionFitTip/blob/master/doc/Frontend-diagrama-web.png)
![diagramaFrontMobile](https://github.com/MatiCava/GestionFitTip/blob/master/doc/Frontend-diagrama-mobile.png)
![diagramaFrontDesktop](https://github.com/MatiCava/GestionFitTip/blob/master/doc/Frontend-diagrama-desktop.png)