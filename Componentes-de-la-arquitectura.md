# Arquitectura de la aplicación
* Para el forntend utilizamos **Ionic framework**. Esto nos premite crear una interfaz mobile y web de una manera sencilla.
* Ionic utiliza **Apache Cordova** y **Angular**. Por lo tanto, cada vista tiene su componente de angular y su html con elementos que provee ionic.
* Para el ruteo utilizamos los componentes NavController y IonicPage, propias de Ionic.
* Para la comunicación con el servidor contamos con dos servicios principales ( llamados providers en ionic) que realizan las request al servidor.
* Para la creación de la API Rest usamos **Spring Boot**. Utilizamos los Controllers de Usuario y Rutina para resolver la mayoría de las request.
Contamos con servicios implementados con **Spring** para las transacciones.
* Para la base de datos utilizamos una base relacional en **Postgresql**.
* Por último para la interacción con la base de datos utilizamos **Hibernate**. Las clases principales tienen sus respectivos DAOs.


# Diagrama arquitectura
![diagramaBack](https://github.com/MatiCava/GestionFitTip/blob/master/doc/Diagrama%20Backend.png)
![diagramaFront](https://github.com/MatiCava/GestionFitTip/blob/master/doc/Frontend%20diagrama.png)