## Validación de requisitos
Para la validación de requisitos, crearemos un issue destinado a nuestro jefe, para saber si partimos de una base correcta.
## Asignación de componentes
* La iteración 1 será realizada por Pablo Díaz y José Luis Nieto
* La iteración 2 será realizada por David Gómez y Johnatan Mora
* La iteración 3 será realizada por Pablo Porrero y Pablo Díaz
* La iteración 4 será realizada por José Luis Nieto y David Gómez
* La iteración 5 será realizada por Johnatan Mora y Pablo Porrero
* La iteración 6 será realizada por Pablo Díaz, José Luis Nieto, David Gómez, Johnatan Mora y Pablo Porrero

## Validación de componentes
Para la validación de requisitos hemos decidido que en el momento de cierre de un issue, se hará una reunión de todos los miembros del equipo para determinar si el trabajo aportado es correcto.

## Almacenamiento de versiones e incrementos
Para el control y almacenamiento de versiones vamos a hacer uso de la herramienta "Git", al cual tendrán acceso todos los miembros del equipo, así como nuestro jefe Ismael Caballero, con el uso de esta herramienta solventaremos problemas como las posibles modificaciones de distintos miembros del grupo, ya que en el repositorio siempre estará el código actualizado, además vamos a hacer uso de la técnica de branching, para el desarrollo de los distintos componentes del proyecto.

## Branching
En este caso, vamos a hacer uso de 7 ramas distintas, una para cada iteración, así como la rama master, en la que se ubicará el código actualizado para su despliegue en producción.
- Ramas para cada iteración: En cada una de estas ramas, se irá construyendo las nuevas características, que una vez estas estén finalizadas y comprobadas se incorporarán a la rama main.

## Construcción del sistema
Vamos a necesitar crear un sistema ejecutable y completo, al compilar y vincular los componentes del sistema, librerías externas, archivos de configuración, etcétera, para ello vamos a hacer uso de la herramienta "Maven", para crear el sistema ejecutable, además como hemos dicho vamos a hacer uso de "Git", para la gestión y control de versiones, a parte del uso de "Visual Paradigm" para el diagramado y creación de diseños.

## Control de versiones
Para el control de versiones vamos a hacer uso de "Semantic Versioning" con el uso del formato major.minor.patch:
- Major: Este nos servirá para aumentar la versión del componente cuanto se implementen cambios que rompen la compatibilidad.
- Minor: Cambios que no rompen la compatibilidad de las dependencias.
- Patch: Arreglos de fallos que no cambian la interfaz de una clase.

## Versiones de las construcciones:
* Iteración 1 -> (18/11)
* Iteración 2 -> (18/11)
* Producto Mínimo Viable (18/11)
* Iteración 3 -> (25/11)
* Iteración 4 -> (23/11)
* Iteración 5 -> (30/11)
* Iteración 6 -> (1/12)

## Gestión de las Liberaciones
**Producto Mínimo Viable: (18/11)**
El producto mínimo viable será una versión del producto con las características mínimas pero suficientes que permite determinar si se satisfacen los requisitos más importante de los clientes, por eso, consistirá en la línea base de la arquitectura, y, por lo tanto, su fecha será después de terminar la fase de elaboración.

**Release (Alpha): (2/12)**
Consistirá en la primera fase de lanzamiento para el comienzo de las pruebas software, para que se resuelvan problemas de estabilidad.

**Release (Beta): (10/12)**
Consistirá en la segunda fase de lanzamiento para que todas las características del código estén completas, después de los errores encontrados durante la fase Alpha.

**Release (Final): (20/12)**
En esta última fase se liberará el producto final como versión definitiva y comercializable.



