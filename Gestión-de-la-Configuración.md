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
Vamos a contar con una rama para cada una de las iteraciones, con su respectiva rama de testing, también vamos a tener una rama Alpha, donde se hará el despliegue para el release alpha, otra para Beta donde se hará el despliegue respectivo a la versión Beta y una rama main, en la que se ubicará el código actualizado para su despliegue en producción y contaremos con 2 ramas más para el testing de la versión Alpha y la versión Beta.
- Ramas para cada iteración: En cada una de estas ramas, se irá construyendo las nuevas características, que una vez estas estén finalizadas y comprobadas se incorporarán a la rama main.
- Ramas testing: En estas ramas se llevaran a cabo fixes del código de cada iteración.

## Construcción del sistema
Vamos a necesitar crear un sistema ejecutable y completo, al compilar y vincular los componentes del sistema, librerías externas, archivos de configuración, etcétera, para ello vamos a hacer uso de la herramienta "Maven", para crear el sistema ejecutable, además como hemos dicho vamos a hacer uso de "Git", para la gestión y control de versiones, a parte del uso de "Visual Paradigm" para el diagramado y creación de diseños.

## Control de versiones
Para el control de versiones vamos a hacer uso de "Semantic Versioning" con el uso del formato major.minor.patch:
- Major: Este nos servirá para aumentar la versión del componente cuanto se implementen cambios que rompen la compatibilidad.
- Minor: Cambios que no rompen la compatibilidad de las dependencias.
- Patch: Arreglos de fallos que no cambian la interfaz de una clase.

## Versiones de las construcciones:
#### Aplicación Peregrinos:
* Componente 1 -> v 0.1.0 (18/11)

En la iteración 1 se desarrollará el componente 1, con la funcionalidad de **mostrar información de los caminos**, que nos dará lugar a la versión 0.1.X, siendo X el número de fixes, que hayamos aplicado al componente. Este componente será desarrollado en la rama "iteracion 1" y sus fixes se realizarán en la rama de "it1-testing".
* Componente 2 -> v 0.2.0 (18/11)

En la iteración 2 se desarrollara el componente 2, con la funcionalidad de **planificar las etapas en función de los recursos disponibles**, que nos dará lugar a la versión 0.2.X, siendo X el número de fixes, que hayamos aplicado al componente. Este componente será desarrollado en la rama "iteracion 2" y sus fixes se realizarán en la rama de "it2-testing".

#### Aplicación Dueños de Negocio:
* Componente 3 -> v 0.3.0 (25/11)

En la iteración 1 se desarrollara el componente 1, con la funcionalidad de **poder añadir, borrar o modificar o mostrar información sobre los negocios**, que nos dará lugar a la versión 0.3.X, siendo X el número de fixes, que hayamos aplicado al componente. Este componente será desarrollado en la rama "iteracion 1" y sus fixes se realizarán en la rama de "it3-testing".
* Componente 4 -> v 0.4.0 (23/11)

En la iteración 4 se desarrollara el componente 4, con la funcionalidad de poder **leer o responder comentarios**, que nos dará lugar a la versión 0.4.X, siendo X el número de fixes, que hayamos aplicado al componente. Este componente será desarrollado en la rama "iteracion 4" y sus fixes se realizarán en la rama de "it4-testing".

#### Aplicación Dueños de Pilgrimfy:
* Componente 5 -> v 0.5.0 (30/11)

En la iteración 5 se desarrollará el componente 5, con la funcionalidad de **número de peregrinos que usan o han usado la aplicación**, que nos dará lugar a la versión 0.5.X, siendo X el número de fixes, que hayamos aplicado al componente. Este componente será desarrollado en la rama "iteracion 5" y sus fixes se realizarán en la rama de "it5-testing".
* Componente 6 -> v 0.6.0 (1/12)

En la iteración 4 se desarrollara el componente 6, con la funcionalidad de **número de peregrinos satisfechos**, que nos dará lugar a la versión 0.6.X, siendo X el número de fixes, que hayamos aplicado al componente. Este componente será desarrollado en la rama "iteracion 6" y sus fixes se realizarán en la rama de "it6-testing".

* Producto Mínimo Viable -> v 0.7.0 (2/12)

## Gestión de las Liberaciones
**Producto Mínimo Viable: v 0.7.0 (2/12)**
El producto mínimo viable será una versión del producto con las características mínimas pero suficientes que permite determinar si se satisfacen los requisitos más importante de los clientes, por eso, consistirá en la línea base de la arquitectura, y, por lo tanto, su fecha será después de terminar la fase de elaboración.

**Release (Alpha): v 0.7.0 (2/12)**
Consistirá en la primera fase de lanzamiento para el comienzo de las pruebas software, para que se resuelvan problemas de estabilidad.

**Release (Beta): v 0.8.0 (10/12)**
Consistirá en la segunda fase de lanzamiento para que todas las características del código estén completas, después de los errores encontrados durante la fase Alpha.

**Release (Final): v 1.0.0 (20/12)**
En esta última fase se liberará el producto final como versión definitiva y comercializable.



