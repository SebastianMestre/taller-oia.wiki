# Introducción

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

# Complejidad Asintótica

La complejidad asíntotica (o complejidad, a secas) es una forma de medir a grandes rasgos
la eficiencia de un programa.

Al usar complejidad para medir programas, los agrupamos en grupos, que llamamos "clases de
complejidad".

Estas son las ideas importantes de usar complejidad:

- Hay un orden fijo entre las clases de complejidad
- Si un programa está en una clase de complejidad menor que otro, casi seguro que el primero es más rápido.
- Si sabemos la clase de complejidad de un programa, podemos estimar el tiempo de ejecución que tendrá al enviarlo para evaluación.

Usando estas herramientas podemos darnos una idea de antemano, de qué complejidad
tiene que tener la solución a un problema, y así descartamos muchas posibles ideas,
sin tener que pensar en todos los detalles.

La complejidad está dada por una expresión que representa la cantidad de operaciones que realiza un programa.

Mas concretamente, expresamos la complejidad cómo una función de algún parámetro de la entrada. Por
lo general, el tamaño del conjunto de datos, al que solemos llamar n. Para indicar complejidad
escribimos la ley de la función entre paréntesis, siguiendo la letra 'O'. Por ejemplo: O(n)

Ejemplos:

La función de abajo tiene complejidad O(n), porque el bucle realiza n iteraciones.

```c++
int suma(int datos[], int n) {
    int resultado = 0;
    for (int i = 0; i < n; ++i)
        resultado += datos[i];
    return resultado;
}
```

La función de abajo tiene complejidad O(n\*n), porque el bucle interno realiza n
iteraciones, y se repite n veces, para un total de n\*n iteraciones.

```c++
int inversiones(int datos[], int n) {
    int resultado = 0;
    for (int i = 0; i < n; ++i)
        for (int j = 0; j < n; ++j)
            if (i < j && datos[i] > datos[j])
                resultado += 1;
    return resultado;
}
```

Es importante notar que a los fines de la complejidad, si un programa realiza n,
2\*n, n+50, etc. operaciones, es todo lo mismo, y la complejidad es O(n).

Lo mismo pasa si el programa realiza n operaciones rápidas (como sumar enteros),
o n operaciones lentas (como calcular raices cuadradas): en ambos casos es O(n).

Aparte, si un programa hace dos cosas con distintas complejidades, la complejidad
del programa es la mas grande de esas dos

Ejemplo:

Este programa tiene complejidad O(n\*n)

```c++
int cosa_loca(int datos[], int n) {
    int x1 = suma(datos, n);          // complejidad O(n)
    int x2 = inversiones(datos, n);   // complejidad O(n*n)
    return x1 + x2;
}
```

Ejercicio: dar las complejidades de estas funciones

```c++
int f0(int n) {
  int res = 0;
  for (int i = 0; i < n; ++i)
      res = res + i;
  return res;
}

int f1(int n) {
  int res = 0;
  for (int i = 0; i < n; ++i)
      res = res + sqrt(i);
  return res;
}

int f2(int n) {
  int res = 0;
  for (int i = n-1; i >= 0; --i)
      res = res + 50;
  return res;
}

int f3(int n) {
  int res = 0;
  for (int i = 0; i < n; ++i)
      for (int j = 0; j < n; ++j)
          res = res + 1;
  return res;
}

int f4(int n) {
  int res = 0;
  for (int i = 0; i < n; ++i)
      for (int j = i; j < n; ++j)
          res = res + 1;
  return res;
}

int f5(int n) {
  int res = 0;
  for (int i = 0; i < n; ++i)
      for (int j = 0; j < i; ++j)
          res = res + 1;
  return res;
}

// (*)
int f6(int n) {
  int res = 0;
  for (int i = 1; i < n; i = i * 2)
      res = res + 1;
  return res;
}

// (*)
int f7(int n) {
  int res = 0;
  for (int i = n; i > 0; i = i / 2)
      res = res + 1;
  return res;
}
```