# Resumen de contenidos

**Medición y estimación ágil**

Los dos conceptos claves son que no se mide el trabajo ya hecho sino el restante y que se mide empleando unidades relativas.

**Tiempo real y tiempo ideal**

El tiempo ideal es el tiempo de trabajo en condiciones ideales. Por lo tanto, a la hora de estimar es importante ser conscientes de la diferencia entre el tiempo ideal y el tiempo real.


**Principios y valores scrum**

Principios:
* Entrega de valor.
* Mejora continua.
* Desarrollo iterativo e incremental.
* Ritmo de trabajo sostenible
* Atención continua a la excelencia.
* Operativa visible
* Cadencia y sincronización global.
* Personas sobre procesos.


Valores:
* Asertividad.
* Valoración del talento.
* Claridad.
* Confianza.
* Estructura des jerarquizada.
* Propósito común.



**Desarrolladores**

Responsable de producir un incremento para el cliente con cada iteración.

**Scrum master**

Garantiza que el marco scrum funcione

**Artefactos**

Los artefactos facilitan el desarrollo de los principios ágiles

**Pila del producto**

permite asumir la variabilidad del entorno de negocio
Hace posible el principio de desarrollo iterativo 
El propietario y el equipo comparten la visión del producto

**Pila del sprint**

Es el artefacto que delimita el trabajo de un incremento
Es una herramienta de comunicación interna

**Incremento**

La presentación de una parte del producto terminada


**Eventos**

**Sprint**

Mejora continua
Ritmo de trabajo sostenible
Cadencia y sincronización global

**Reunión de planificación del sprint**

Equipo y product owner colaboran de forma directa

**Scrum diario**

En esta reunión el equipo se ubica

**Revisión del sprint**

El equipo vuelve a colaborar directamente con el propietario.

**Retrospectiva del sprint**

Se analizan los métodos de trabajo empleados por el equipo.

**Prácticas para flexibilizar scrum:**

* Gráfico burn down.
* Estimación de póquer.
* Kanban.
* Trabajo en pareja.
* Técnicas a prueba de errores.
* Estimación en la pared.
* Gráfico de producto.
* Diagrama de espina.
* Diagrama de árbol.


# Glosario de términos
**ARTEFACTO:** herramienta de scrum que facilita el desarrollo de los principios ágiles.  

**PRÁCTICAS PARA FLEXIBILIZAR EL SCRUM:** tienen varias funciones: dar forma a pilas de producto, historias de usuario, representar con imágenes la visión del producto, conducir eventos y reuniones, y estimar tareas.  

**GRÁFICA BURN DOWN:** gráfico el cual monitoriza el ritmo de avance para detectar desviaciones que puedan comprometer la entrega final del Sprint. El eje Y representa los días del Sprint; mientras el eje X representa los puntos de trabajo que faltan por realizar.  

**ESTIMACIÓN DE PÓQUER:** juego de planificación utilizado para conducir las reuniones en las que se estima el esfuerzo y la duración de las tareas, además de evitar las discusiones sobre las diversas opciones de implementación. Cada participante dispone de un juego de cartas -de valores: ½, 1, 2, 3, 5, 6, 7 e infinito- en el que se muestra el esfuerzo estimado en la estimación de cada tarea. El uso más extendido de este juego es empleando  números de Fibonacci en la que se muestra una carta para estimar una tarea, por lo que al aumentar el tamaño de las tareas aumentará el margen de error. También es frecuente utilizar una carta de interrogación para señalar que no se puede realizar una estimación y una carta alusiva que determina la necesidad de un descanso.  

**WIP:** consiste en el número máximo de tareas que pueden estar a la vez en la misma fase del proceso (work in process). Gracias a ellos se consigue paliar el efecto negativo de la ausencia de hitos temporales en el tablero Kanban.  

**PAIR PROGRAMMING:** también denominado programación en pareja, consiste en asignar una misma tarea a dos personas de forma simultánea y conjunta, en la que se alterna la ejecución y supervisión entre ambos miembros. 

**TDD:** consiste en desarrollar en primer lugar las pruebas que el código debe pasar y después el código (test driven development), utilizado en la programación ágil.  

**POKA-YOKE:** técnica a prueba de errores utilizados para hacer imposible el error humano o bien resaltar el error de forma evidente una vez se haya producido.  

**VERSION BETA:** versión de software que ha pasado la etapa de prueba interna, llamada "Alfa" y ha sido lanzada a los usuarios para pruebas públicas. La versión Beta del software suele ser un prototipo del producto final destinado al lanzamiento público.

**LEY DE PARKINSON:** el trabajo (el alcance y el coste) tiende a expandirse hasta ocupar todo el tiempo disponible.

# Diagrama conceptual
Debido a que las imágenes del repositorio pierden calidad al ser enlazadas en la Wiki, si se desea obtener el diagrama conceptual con mayor calidad se recomienda descargar la imagen (de esta manera recuperará su calidad original). De igual manera, se subirá el esquema segmentado en varias partes para poder observarlo con mayor resolución.

### Medición y estimación ágil
![](https://github.com/SamuelLozanoJuarez/Ing_Gest_Poyectos/blob/main/Medici%C3%B3n%20y%20estimaci%C3%B3n.jpeg)
### Principios y valores scrum
![](https://github.com/SamuelLozanoJuarez/Ing_Gest_Poyectos/blob/main/Principios%20y%20valores.jpg)
### Prácticas para flexibilizar scrum
![](https://github.com/SamuelLozanoJuarez/Ing_Gest_Poyectos/blob/main/Flexibilidad%20SCRUM.jpg)

# Preguntas de comprensión
* **¿Qué criterios existen para estimar una tarea siguiendo la estimación de póquer?**

>La estimación Póquer se utiliza para planificar el sprint. Cada miembro del equipo dispone de un juego de cartas, el mas usado suele ser el que tiene números en sucesión de Fibonacci. cada miembro del equipo muestra una carta para estimar la duración de la tarea, una vez mostradas las cartas existen distintas alternativas como seleccionar la media de las estimaciones, la mas optimista o la mas conservadora.
En el caso que exista mucha dispersión entre alguna de las cartas mostradas se puede preguntar a los miembro del equipo en que se han basado para tomar esa decisión y una vez explicados volver a estimar la duración todos los miembros del equipo.
En algunas ocasiones las estimaciones mostradas por el equipo pueden ser muy elevadas e incluso aparecer algún símbolo de infinito, en este caso seria conveniente pedir al product owner que simplifique la tarea en en tareas más pequeñas y volver a valorarlas 

* **¿ Que significa que la línea de avance este por arriba o por abajo de la diagonal de un gráfico burn down?**

>Este gráfico se actualiza diariamente con el trabajo que aun queda por realizar para terminar la tarea. 
La diagonal del gráfico muestra el avance que se tiene que realizar diariamente para realizar la tarea gradualmente y finalizarla en el plazo estimado.
Si la línea de avance esta por encima durante varios días, esto significa que el trabajo pendiente de realizar a esa altura del sprint es mayor que lo planificado y que es posible que al finalizar el sprint dicha tarea no se finalice. Esto sucede porque a la hora de estimar la duración de la tarea en el sprint se pensó que la tarea era mas sencilla  que en lo que en realidad era.
Si por el contrario la línea de avance se encuentra por debajo de la diagonal del gráfico, significa que queda menos trabajo que lo planificado para terminar la tarea y que la tarea se terminará antes que se termine el sprint, en este caso en la estimación de la duración de la tarea se pensó que la tarea era mas difícil que lo que realmente era.

* **Explica el funcionamiento de un diagrama de espina de pez y de árbol**

>El diagrama de espina de pez es un diagrama de causa-efecto que se utiliza para identificar las causas de un problema. El problema se coloca a la derecha del diagrama y desde el problema surge una espina central sobre la cual podrán ir surgiendo espinas mas pequeñas, las cuales son llamadas causas menores.
Sobre las espinas mas pequeñas se irán añadiendo las diferentes causas y se realizara una pregunta de porque sucede dicha causa hasta obtener todas las posibles opciones.
Estos diagramas permiten ver todas las posibles causas de un problema de una forma muy visual y es bastante útil en el trabajo de equipo.
>
>El diagrama de árbol , es otro tipo de diagrama que también nos permite representar un problema.
En las raíces del árbol se encuentran las causas del problema, en el tronco se representa el problema principal y en las hojas o ramas se representan los efectos o las consecuencias.
De esta forma de un vistazo se puede entender que es lo que esta ocurriendo ( el problema), porque esta ocurriendo ( las causas) y que esta provocando(efectos y consecuencias)

* **¿ Cuales son las funciones del Scrum master?**

>La función del Scrum Master  es que la metodología scrum funcione, para ello tendrá que moderar las reuniones de scrum diarias y ayudar a que se resuelvan los problemas que aparecen en las reuniones diarias para que el equipo pueda avanzar según lo planificado, resumiendo se puede decir que las principales funciones del Scrum Master son eliminar los impedimentos y ayudar a ser mas productivo al equipo.
En ocasiones el Scrum Master también puede tener otras responsabilidades , como por ejemplo tareas del Product Owner  como el product backlog y el sprint backlog pero si el equipo es estable y consolidado es aconsejable distribuir las responsabilidades entre los miembros del equipo.
 
* **¿ Que son los puntos de historia?**

>Los puntos de historia es una unidad relativa que ayuda a estimar la duración de una tarea comparándola con una tarea ya conocida.
Los puntos de historia son diferentes para cada equipo de Scrum , ya que cada equipo determina una tarea referencia con la que se compararan las demás tareas y dependiendo de la dificultad y de la complejidad de la nueva tarea respecto a la tarea referencia se determinan los puntos de historia necesarios.
Los puntos de historia sirven para dimensionar la estimación de una tarea y conocer la dificultad que supone dicha tarea para cada miembro del equipo , ya que dependiendo de los conocimientos y experiencia de cada miembro del equipo cada tarea les resultara mas o menos fácil.  


# Enlaces de interés de la página [Agile Alliance](https://www.agilealliance.org/)
En fundamentos de la agilidad, los enlaces de interés son: 
1.	https://www.agilealliance.org/glossary/atdd/ : Se introduce al desarrollo guiado por pruebas o ATDD. 
2.	https://www.agilealliance.org/glossary/epic/ : Proporciona información sobre lo que es una historia de gran tamaño de usuario (epic).
3.	 https://www.agilealliance.org/ : útil para explicar conocimientos básicos sobre estimación ágil.  
4.	https://www.agilealliance.org/glossary/facilitation/ : trata sobre lo que es un facilitador en una reunión. 
5.	https://www.agilealliance.org/glossary/incremental-development/ : explica lo que es el desarrollo incremental
6.	https://www.agilealliance.org/glossary/information-radiators/ : proporciona información sobre lo que es un radiador de información. 
7.	https://www.agilealliance.org/glossary/iterative-development/ : se puede extraer información sobre el desarrollo iterativo. 
8.	https://www.agilealliance.org/glossary/kanban/ : desarrolla Kanban.
9.	https://www.agilealliance.org/glossary/pairing/ : trata sobre la programación/trabajo en pareja. 
10.	https://www.agilealliance.org/glossary/poker/ : proporciona información sobre la planificación/estimación de póquer.  
11.	https://www.agilealliance.org/glossary/relative-estimation/ : explica la estimación relativa. 
12.	https://www.agilealliance.org/glossary/taskboard/ : se desarrolla información sobre el tablero de tareas. 
13.	https://www.agilealliance.org/glossary/user-stories/ : trata sobre la historia de usuario
