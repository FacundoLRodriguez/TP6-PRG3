# RESPUESTAS

## Pregunta 1
`Collections.sort()` requiere que los elementos de la lista implementen la interfaz genérica `Comparable` para poder determinar de forma autónoma su "orden natural". Como la clase `Estudiante` es un tipo de dato personalizado, Java no sabe qué criterio usar para ordenarlo (¿por promedio, por edad, por nombre?). Al no implementar dicha interfaz, la clase no cumple con el contrato que exige el método `sort()`, lo que dispara un error en tiempo de compilación por incompatibilidad de tipos.

## Pregunta 2
Se eligió el `promedio` (de mayor a menor) porque representa el mérito académico, siendo el criterio más intuitivo y común para el negocio escolar. Si mañana surgiera un nuevo requisito para ordenar por `cantidadMateriasAprobadas`, no se debería modificar el método `compareTo`**. Alterar el orden natural rompería el principio Abierto/Cerrado (OCP) y afectaría negativamente a cualquier otra parte del sistema que ya dependa del orden por promedio. Para este nuevo escenario, lo correcto es implementar un `Comparator` externo.

## Pregunta 3
Acoplar múltiples lógicas de ordenamiento dentro de la clase de dominio rompe dos principios fundamentales de SOLID:
1. Principio de Responsabilidad Única (SRP): La clase `Estudiante` sumaría una responsabilidad extra que no le compete (gestionar sus datos y, además, conocer las reglas de ordenación según el contexto de la aplicación).
2. Principio de Abierto/Cerrado (OCP): Cada vez que el sistema requiera una nueva forma de ordenar, estaríamos obligados a modificar el código fuente de la clase `Estudiante` en lugar de extenderlo mediante nuevas clases o expresiones lambda.


## Pregunta 4
El overflow o desbordamiento ocurre cuando el resultado de una operación aritmética supera el valor máximo positivo o mínimo negativo que permite almacenar un tipo primitivo `int` (32 bits). 
El truco de la resta `(e1.getEdad() - e2.getEdad())` provoca este error ante valores extremos (por ejemplo, si restamos un número muy grande de uno negativo). Al desbordarse, el valor resultante "da la vuelta" (wrap-around) invirtiendo su signo matemático. Esto rompe el contrato de transitividad y simetría de las interfaces de comparación de Java, dando un orden totalmente erróneo. `Integer.compare(a, b)` evita este peligro porque no realiza restas; internamente utiliza operadores relacionales lógicos (`<`, `>`, `==`) devolviendo estrictamente `-1`, `0` o `1`.

## Pregunta 5
Se está aplicando el Patrón Strategy (Estrategia) mapeado a un catálogo. En lugar de una estructura de control rígida y procedural como un `switch` o una cadena de `if-else`, se encapsula cada algoritmo de ordenamiento en una estrategia independiente basada en la interfaz `Comparator`. 
A través del polimorfismo, el Service delega la acción de ordenar al comparator recuperado dinámicamente del mapa en tiempo de ejecución. Es preferible porque desacopla el código de control, logrando que el sistema sea modular y fácilmente extensible (cumpliendo con OCP): agregar un nuevo criterio de ordenación solo requiere añadir una línea al mapa, sin tocar la lógica del controlador ni del servicio.


