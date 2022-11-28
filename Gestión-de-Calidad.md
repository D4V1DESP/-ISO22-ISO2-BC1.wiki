# Características de Calidad Software
En este apartado, vamos a tratar las distintas características de calidad que hemos decidido implementar a nuestro proyecto, todas estas discutidas en la reunión realizada el 28/11/2022 (quedando reflejado en el ['Acta de reunión 28/11/2022'](https://github.com/D4V1DESP/-ISO22-ISO2-BC1/wiki/Actas-de-reuniones#acta-de-la-reunión-28112022)) y como la implementación de las mismas afectarían tanto a los requisitos funcionales y no funcionales, así como a la planificación del proyecto en cuanto a esfuerzo a realizar.

# Corrección Funcional
Para poder conseguir una corrección funcional, con la que podamos garantizar un grado de cobertura alto, necesitaremos llevar a cabo una serie de requisitos no funcionales, como serían el uso de casos de prueba que sigan la función MINI MAX, con la que conseguiremos que con muy pocos casos de prueba, podamos probar la mayor parte del sistema, alcanzando así un gran grado de cobertura del sistema, con lo que tendremos la certeza, de que nuestro sistema será menos propenso en cuanto al surgimiento de errores.

La implementación de esta característica de calidad, nos supondría tener que contar con un aumento en el número de testers a nuestra disposición, o por otro lado realizar un aumento en el número de horas que se utilizan para la fase de pruebas de cada una de las iteraciones en el PUD. Buscaremos conseguir un grado de cobertura del 90%, para tener un respaldo en el momento de entrega del sistema al cliente.

# Protección frente a errores de usuario
Con esta característica, conseguiremos minimizar el número de casos de error que se puedan producir por causa del usuario. Para alcanzar este objetivo realizaremos un aumento en el número de casos de prueba, basando estos en la perspectiva a nivel de usuario, haciendo casos de prueba con valores que supongamos que el usuario pueda introducir, para así poder controlar un mayor número de excepciones.

La implementación de esta característica nos supondrá un aumento en el esfuerzo a realizar en las fases de prueba de cada iteración en el PUD, sobre todo en aquellos lugares, donde podamos prever que es más propenso el número de errores del usuario.

# Confidencialidad 
Para esta subcaracterística de seguridad, con la que aseguraremos que los datos de nuestros usuarios estén protegidos, y su acceso solamente pueda ser por entidades autorizadas. Para poder realizar la implementación de esta característica de calidad, tendremos que realizar distintos requisitos no funcionales.

Haremos uso de LDAP (Lightweight Directory Access Protocol), se trata de un protocolo, con el cuál vamos a conseguir contar con una validación externa de los usuarios que hagan uso de nuestra aplicación, a parte de que con ello reduciremos el tiempo en implementación, garantizando conseguir un grado de confidencialidad, con el coste de una mensualidad por el uso de este protocolo.