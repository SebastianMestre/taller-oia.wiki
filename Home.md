Esta es una wiki de programación competitiva, dirigida a estudiantes del politécnico
que participan del taller de OIA. Incluye información sobre C++, algoritmos, y
consejos para tener en cuenta a la hora de competir. Aparte, en el mismo repositorio
hay un curso de C++, el lenguaje de programación que se usa en OIA e IOI.

## Sobre el apunte

En el apunte se dan ejercicios. Los que están marcados con un (\*) son particularmente difíciles.

Al hablar sobre usar la consola, se presupone un entorno basado en Linux.
 
## Enlaces útiles

- [Juez de la OIA](http://juez.oia.unsam.edu.ar/) - Sitio para leer y enviar soluciones a problemas de la OIA
- [Foro de la OIA](http://foro.oia.unsam.edu.ar/) - Sitio para discutir y pedir ayuda
- [Wiki de la OIA](http://wiki.oia.unsam.edu.ar/) - Sitio con recursos sobre el contenido de la OIA
- [Temario de la OIA](http://www.oia.unsam.edu.ar/wp-content/uploads/2020/02/temario-orientativo-oia.pdf)
- [CSES](https://cses.fi/problemset/) - Lista de problemas educativos (en inglés)
- [Competitive Programmer's Handbook (pdf)](https://cses.fi/book.pdf) - Libro gratuito sobre programación competitiva (en inglés)
- [uHunt](https://uhunt.onlinejudge.org/id/339) - Lista de problemas educativos (en inglés)
- [Competitive Programming](https://cpbook.net/) - Libro pago sobre programación competitiva (en inglés, con traducción al español)
- [Codeforces](https://codeforces.com/) - Sitio para competir, charlar, y practicar (en inglés)
- [Canal elsantodel90](https://www.youtube.com/c/Agust%C3%ADnSantiagoGuti%C3%A9rrezelsantodel90) - Canal de YouTube sobre programación competitiva (Agustín Santiago Gutiérrez)
- [Canal OIA UNLaM](https://www.youtube.com/c/OIAUNLaM) - Canal de YouTube sobre programación competitiva (Universidad de La Matanza)

## Puntaje

En la OIA, cada problema puede otorgar un máximo de 100pts.

Para obtener este puntaje, el participante debe enviar una solución que solucione los
casos de prueba (que son secretos) de forma correcta y con un rendimiento adecuado.

Si la solución de un participante no cumple con los requisitos del problema, puede
recibir puntaje parcial, o no recibir ningún punto. En estos casos el juez da un veredicto
que indica por qué no se otorgaron más puntos:

- WA/respuesta incorrecta: el código enviado no resuelve correctamente algunos casos.
- RTE/error de ejecución: el código enviado experimenta un error al ejecutar (suele ser el famoso segfault).
- CE/error de compilación: el código enviado experimenta un error al compilar.
- TLE/límite de tiempo excedido: el código enviado tarda demasiado tiempo en ejecutar.
- MLE/liḿite de memoria excedido: el código enviado usa demasiada memoria

Para determinar el puntaje parcial, cada problema define condiciones distintas pero se
siguen un par de reglas.

Primero, el problema se divide en subtareas, que son versiones
especializadas y más faciles del problema, donde cada una aporta una cantidad de puntos
menor a 100.

Segundo, si se envia una solución que obtiene puntos en una subtarea, esos
puntos se mantienen permanentemente.

Tercero, los 100 puntos se obtienen resolviendo todas las subtareas.

Para aclarar, estudiemos esta situación: Primero se envia una solución que obtiene
15pts en la subtarea 1, y 0 en todas las demás. Después se envía una solucion que
obtiene 15pts en la subtarea 2, y 0 en todas las demás. En este caso, al participante
se le otorgan 30pts.

# Estrategia

Mas allá del conocimiento específico, competir requiere de una serie de habilidades
transversales. Esta sección apunta a armar a un participante con las herramientas
necesarias para afrontar una competencia sin volverse loco, y poder divertirse.

## Subtareas

En general es mala idea apuntar a sacar 100pts en un problema cuando hay
10pts o 15pts que salen fácil en ese u otro problema. Como reglita, solo tendríamos
que ponernos a pensar en el caso general de un problema una vez que tenemos mas de
0pts en todos los problemas.

Matemáticamente, la cuenta es muy fácil. Si esta relacion vale (y ojo que casi siempre vale)

    (probabilidad de sacar 15pts o más) x 15 > (probabilidad de sacar 100pts) x 100

entonces la conclusión es simple: **Hay que robar puntos**.

## Resolución de Problemas

Una de las herramientas mas potentes del cerebro humano es la capacidad de
reconocer patrones y relaciones visualmente. Para aprovechar esto, está bueno
hacer muchos dibujos. Algunas ideas:

- Dado un grafo, dibujarlo.
- Dados dos arrays de longitud N, interpretar los elementos de uno como coordenadas-x, y los del otro como coordenadas-y en el plano cartesiano.
- Dado un arbol, dibujarlo como un camino largo (un diámetro), y varias ramas chicas que le cuelgan.

**nota:** Estas ideas particulares dependen de conocimientos especificos, asique
está bueno releer esta sección después de aprender una técnica nueva.

## Estado Físico y Mental

En una competencia lo que más afecta nuestro rendimiento son los nervios, el cansancio
y el estado de ánimo. Algunas ideas para combatir estos efectos:

- tomar agua durante la competencia (la deshidratación en una competencia de 5 horas es muy real)
- ir al baño durante la competencia (alejarse de la competencia un rato ayuda a bajar los nervios)
- hacer competencias en internet para acostumbrarse