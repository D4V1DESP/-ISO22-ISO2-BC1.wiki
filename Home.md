# Pilgrimfy: Gestión de Soporte al Peregrino en el Camino de Santiago.
Enunciado: [Pilgrimfy](https://campusvirtual.uclm.es/mod/resource/view.php?id=747428)

Integrantes del grupo de trabajo:
- [David.Gomez31@alu.uclm.es](mailto:David.Gomez31@alu.uclm.es)
- [Johnatan.Mora@alu.uclm.es](mailto:Johnatan.Mora@alu.uclm.es)
- [JoseLuis.Nieto1@alu.uclm.es](mailto:JoseLuis.Nieto1@alu.uclm.es)
- [Pablo.Porrero@alu.uclm.es](mailto:Pablo.Porrero@alu.uclm.es)
- [Pablo.Diaz12@alu.uclm.es](mailto:Pablo.Diaz12@alu.uclm.es)

## Requisitos Funcionales:
- 1º REQ: Poder añadir, borrar, modificar y mostrar la información sobre los negocios.
- 2º REQ: Leer y responder los comentarios de los peregrinos.
- 3º REQ: Mostrar información acerca de los distintos caminos.
- 4º REQ: Planificar las etapas en función de la disponibilidad de recursos y tiempo disponibles.
- 5º REQ: Número de peregrinos que han usado y están usando la aplicación.
- 6º REQ: Número de peregrinos que están satisfechos con los diferentes servicios (4 estrellas o más sobre 5).

Cabe destacar que los requisitos 1 y 2 están centrados en funcionalidades relacionadas con los dueños de negocios del camino, los requisitos 3 y 4 con el peregrino, y por último los requisitos 5 y 6 estarán vinculados a los dueños de la aplicación "Pilgrimfy".

## Correspondencia de los requisitos con los Casos de Uso:
- CDU 1 --> REQ 1
- CDU 2 --> REQ 2
- CDU 3 --> REQ 3
- CDU 4 --> REQ 4
- CDU 5 --> REQ 5
- CDU 6 --> REQ 6

Descripción CDU:

> **CDU 1: (Poder añadir, borrar, modificar y mostrar la información sobre los negocios):** Dará a los dueños de negocios del camino la posibilidad de añadir, borrar, modificar y mostrar la información que ellos deseen acerca de sus negocios.

> **CDU 2: (Leer y responder los comentarios de los peregrinos):** El usuario tendrá acceso a la lectura de los comentarios que realicen los peregrinos y, además, también tendrá la posibilidad de responder a ellos.

> **CDU 3: (Mostrar información acerca de los distintos caminos):** El programa imprimirá por pantalla un resumen superficial de todos los caminos disponibles. Si se quiere ver con detalle toda la información de un camino, primero se seleccionará y, tras esto, se imprimirá por pantalla toda la información disponible.

> **CDU 4: (Planificar las etapas en función de la disponibilidad de recursos y tiempo disponibles):** El objetivo será llevar a cabo un seguimiento de los recursos y tiempo restantes para cada uno de los usuarios de la aplicación, para así poder ofrecerle la mejor planificación de etapas disponible según el camino seleccionado.

> **CDU 5: (Número de peregrinos que han usado y están usando la aplicación):** Se tendrá que gestionar el total de personas que hayan usado la aplicación, a su vez también se controlará el número de personas que estarán utilizando la aplicación en tiempo real.

> **CDU 6: (Número de peregrinos que están satisfechos con los diferentes servicios (4 estrellas o más sobre 5)):**
Los dueños de 'Pilgrimfy' tendrán la opción de visualizar el número de peregrinos cuyas valoraciones de los servicios que ofrece la aplicación se encuentren por encima de 4 puntos sobre 5.

## Planificación del PUD:
Para la realización del proyecto vamos a utilizar un sistema cliente/servidor, por el que habrá que desarrollar una parte cliente y otra servidor.
Hemos definido que la línea base de arquitectura se terminará con el desarrollo de los casos de uso CDU3 y CDU4.

Supuestos:
- Una semana de trabajo son 40 horas laborables
- Jornada laboral de 8 horas
- Cobraremos 30€/hora
- Cada persona puede trabajar en cualquier ámbito
- Los días festivos y fines de semana serán no laborables
- Vamos a formar grupos funcionales, juntando los tiempos del cliente con el servidor.
- Un caso de uso se va a realizar en una única iteración
- La unidad mínima de tiempo será la hora
- Si se termina una iteración, no se podrá iniciar otra en el mismo día
- Las tareas se reparten entre las personas del proyecto
- Las iteraciones se podrán solapar siempre y cuando exista un equipo disponible y no existan dependencias con iteraciones anteriores

Tablas de esfuerzos:
- Tabla de esfuerzo del cliente:
Para el desarrollo de las aplicaciones del cliente, hemos juntado las tres aplicaciones de los dueños del negocio, los peregrinos y los dueños de la aplicación en una misma tabla de esfuerzos.
- Los casos de uso 1 y 2 se corresponderán a la aplicación de parte de los dueños del negocio.
- Los casos de uso 3 y 4 formarán parte de la aplicación de los peregrinos.
- Los casos de uso 5 y 6 formarán parte de la aplicación de los dueños de la aplicación.

A medida que se vayan completando dichos requisitos, se especificará los componentes a los que hace alusión
- Tabla de esfuerzo de la aplicación de los dueños del negocio:

![image](https://user-images.githubusercontent.com/114017497/203103381-2505f43a-f7f1-4f4f-9d26-40b818511b0c.png)

- Tabla de esfuerzo de la aplicación de los peregrinos:

![image](https://user-images.githubusercontent.com/114017497/203104158-4ea22d94-037a-47e8-8378-dabb86c6c5ca.png)

- Tabla de esfuerzo de la aplicación de los dueños de la aplicación:

![image](https://user-images.githubusercontent.com/114017497/203104267-91dd75f6-4840-4dbd-bb6b-0835cf750ea1.png)

- Tabla de esfuerzo del servidor:

![image](https://user-images.githubusercontent.com/114017497/200651444-bbb94496-5e67-428e-b575-e1756d36a8b3.png)

- Tabla de esfuerzo aplicando grupos funcionales:

![image](https://user-images.githubusercontent.com/114017497/200651532-fe368bbb-4c0b-48a7-aa0b-dbad8c5b76cb.png)

Tabla de reparto de tareas:

![image](https://user-images.githubusercontent.com/114017497/201994214-5258757d-b830-4a95-82cc-37c3967f89ef.png)

Tabla de planificación:

En esta tabla se queda reflejado el coste, como el tiempo que nos llevará cada iteración, desde el inicio al final del proyecto, teniendo en cuenta como hemos citado en los supuestos, que las tareas se realizaran por varios miembros del equipo.

![image](https://user-images.githubusercontent.com/114017497/203114542-3ece7277-8761-4210-893e-7b66e93d876e.png)


Agenda:

![image](https://user-images.githubusercontent.com/114017497/203115026-f9c30b8f-26c8-433c-b356-4d1c1984c5a1.png)

Teniendo en cuenta 30€/hora como salario para cada persona, así como una jornada laboral de 8 horas al días con 5 días cada semana, contaremos con un presupuesto necesario de 12630€ y esfuerzo total de 401 horas.

Coste total: 12630€

Esfuerzo total: 401 horas







