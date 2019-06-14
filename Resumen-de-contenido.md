# DataGridView
El control DataGridView está diseñado para ser una solución completa para mostrar datos tabulares con formularios de Windows. 
El control DataGridView facilita la definición del aspecto básico de las celdas y el formato de visualización de los valores de las celdas. La celda es la unidad fundamental de interacción para DataGridView. Todas las celdas derivan de la clase base DataGridViewCell.
El control DataGridView proporciona una tabla personalizable para mostrar datos.
Sin especificar un origen de datos, puede crear columnas y filas que contengan datos y agregarlos directamente a DataGridView usando las propiedades Filas y Columnas. También puede usar la colección Filas para acceder a los objetos DataGridViewRow y la propiedad DataGridViewRow.Cells para leer o escribir valores de celda directamente. 
Visual Studio tiene una amplia compatibilidad para el enlace de datos para el control DataGridView de formularios. 
Para conectar un control DataGridView a datos:
En el formulario Load controlador de eventos, enlace el DataGridView el control a la BindingSourcey llamar a la GetData método para recuperar los datos.
Cuadros de Dialogo
Estos tipos de ventanas se conocen como cuadros de diálogo, y hay dos tipos: 
	Modales y 
	No modales.
-	Cuadros de dialogo modales
En la mayoría de los casos, un cuadro de diálogo modal permite que un usuario indique cuando ha terminado con el cuadro de diálogo modal presionando un Aceptar o cancelar botón. Al presionar el Aceptar botón indica que el usuario ha especificado los datos y quiere que la función continúe procesando esos datos. Al presionar el cancelar botón indica que un usuario desea detener la ejecución de la función.
-	Cuadro de dialogo no modales
Un no modal cuadro de diálogo, por otro lado, no impide que un usuario active otras ventanas mientras está abierto, proporciona al menos un cerrar botón para cerrar el cuadro de diálogo y puede proporcionar botones adicionales para ejecutar funciones específicas, como un Buscar siguiente botón para buscar la siguiente palabra que coincide con los criterios de búsqueda de una búsqueda de palabras.
-	Cuadro de mensaje
Un cuadro de mensaje es un cuadro de diálogo que puede usarse para mostrar información textual y permitir a los usuarios tomar decisiones con los botones. En la siguiente figura se muestra un cuadro de mensaje que muestra información de texto, realiza una pregunta y proporciona tres botones al usuario para responderla
Base de Datos
Es un conjunto estructurado de datos que representa entidades y sus interrelaciones además almacena datos con un propósito específico.
Database Management System (DBMS):
En un DBMS una base de datos es un sistema de archivos electrónico.
Arquitectura en 3 niveles
Es un conjunto de datos relacionados entre sí.
Propiedades Implícitas
Una BD representa algún aspecto del mundo real.
Toda BD se diseña, construye y puebla con datos para un propósito específico.
Está dirigida a un grupo de usuarios y tienen ciertas aplicaciones preconcebidas que interesan a dichos usuarios.
Las BD:
-	pueden tener cualquier tamaño.
-	Se pueden generar:
Manualmente 
Mecanicamente 
¿Qué es un Sistema de gestión de Bases de Datos (SGBD)?
Es un conjunto de programas que permite a los usuarios crear y mantener una BD.
Construir una base de datos:
Es el proceso de guardar los datos mismos en algún medio de almacenamiento controlado por el SGBD.
En la manipulación de una BD intervienen funciones como:
-	consultar la BD para obtener datos específicos. 
-	actualizar la BD para reflejar cambios en el minimundo.
-	generar informes a partir de los datos. 
¿Qué es un Sistema de Base de Datos?
Comprende:
-	Los datos
-	El hardware en el que residen,
-	El Sofware
Abstracción de Datos
Independencia entre los programas y los datos
Un SGBD ofrece a los usuarios una representación conceptual de los datos que no incluyen muchos detalles de cómo se almacenan.
Modelos de datos
Es un tipo de abstracción de los datos con que se obtiene esta representación conceptual.
En ellos intervienen conceptos lógicos como:
-	Los objetos
-	Sus propiedades
-	Sus interrelaciones
El modelo de datos oculta los detalles de almacenamiento que no interesan a la mayoría de los usuarios de la BD.
