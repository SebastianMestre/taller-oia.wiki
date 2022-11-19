
# Página en construcción


El problema de la mochila (mejor conocido como "knapsack problem") es uno de los más estudiados de la computación.

En este problema nos dan un conjunto de objetos, cada uno con un peso y un valor. El objetivo es elegir algunos de esos objetos, maximizando el valor obtenido, sin que la suma de sus pesos supere un tope predeterminado (también parte de la entrada del problema).

Formalmente, nos dan una lista de pesos de longitud N, una lista de valores de longitud N y un tope de peso, T, y queremos responder con el mayor valor que se puede obtener sin superar el tope de peso.

Hay muchas variantes y las más conocidas están dadas por las respuestas a las siguientes preguntas:

- Se puede tomar el mismo objeto más de una vez?
- Se pueden tomar objetos parcialmente?

Veamos el caso en el que no se puede tomar el mismo objeto más de una vez, ni se pueden tomar objetos parcialmente. Aparte, tomemos cotas de N<=1000 y T<=100000.

## Primer intento: DP recursiva

Un enfoque que podemos tomar para este problema es DP recursiva. Por ejemplo, lo podríamos implementar como muestra abajo.

```c++
const int MAXN = 1000;
const int MAXT = 100000;

int N, T;
int peso[MAXN];
int valor[MAXN];

int dp[MAXT+1][MAXN+1];
// Devuelve el mayor valor que se puede obtener usando objetos
// desde el i-esimo en adelante, y con suma de peso a lo sumo t.
int mochila(int t, int i) {
  if (i == n) return 0;
  if (t == 0) return 0;
  if (dp[t][i] != -1) return dp[t][i];

  // siempre puedo no tomar el objeto
  int r = mochila(t, i+1);

  // si me queda suficiente espacio, pruebo agarrar el objeto
  if (t >= peso[i])
    r = max(r, mochila(t-peso[i], i+1) + valor[i]));

  return r;
}

int run_mochila() {
  return mochila(T, 0);
}
```

Aunque esto funciona y tiene una complejidad aceptable, es probable que si enviamos esta solución a un juez online recibamos TLE (límite de tiempo excedido). Esto se debe al gran costo de la recursión y otras cosas ???? .

## Segundo intento: DP iterativa

Para ahorrarnos el costo de la DP recursiva, hacemos una conversión directa a DP iterativa.

```c++
int run_mochila() {
  dforn(i, n+1) {
    forn(t, T+1) {
      if (i == n) { dp[t][i] = 0; continue; }
      if (t == 0) { dp[t][i] = 0; continue; }
      int r = dp[t][i+1];
      if (t >= peso[i])
        r = max(r, dp[t-peso[i]][i+1] + valor[i]));
      dp[t][i] = r;
    }
  }
  return dp[T][0];
}
```

Esto va lento porque recorre por columnas en vez de por filas


>No voy a ahondar demasiado (porque no se tanto del tema) pero hay dos cosas para saber:
>
>1. En C los arrays se organizan por filas
>2. Las computadoras modernas, están más optimizadas para acceder a memoria que está cerca entre sí, que a memoria que está lejos entre sí.
>
>Que quiero decir? En C (y C++), un array bidimensional se organiza por filas. Osea es una tira larga de memoria, donde primero viene toda la primer fila, después toda la segunda fila, etc.
>
>Por ejemplo, si tenemos este código:
>
>```int pepe[2][5];
>forn(i,2) {
>  forn(j,5) {
>    pepe[i][j] = i;
>  }
>}
>```
>
>En memoria, pepe es la lista [0 0 0 0 0  1 1 1 1 1]
>
>Entonces, las posiciones pepe[1][0] y pepe[1][1] están pegadas en memoria, pero las posiciones pepe[0][1] y pepe[1][1] están bastante léjos (a 5 ints de distancia en este caso, pero es más si las filas son más grandes).
>
>En tu programa, tenés algo así:
>
>```
>int dp[MAXD][MAXL];
>forn(i,n){
>	forn(j,x){
>		hacer algo con dp[j][i];
>	}
>}
>```
>
>El problema es que de una iteración a la siguiente, j cambia en 1, pero la dirección de `dp[j][i]` cambia un montón (exactamente `MAXL * >sizeof(int)`). Esto hace que cada acceso a memoria sea costoso.
>
>Para resolver esto, podemos transponer la matrix (dar vuelta los indices), quedandonos así:
>
>```
>int dp[MAXL][MAXD]; // al reves que antes
>forn(i,n){
>	forn(j,x){
>		hacer algo con dp[i][j]; // al reves que antes
>	}
>}
>```
>
>Ahora, de una iteración a la siguiente, cuando j cambia en uno, la dirección de `dp[i][j]`, cambia muy poquito (exactamente `sizeof(int)`, que es 4 probablemente). Entonces, como los accesos a memoria son cercanos, anda más rápido.


## Solución 1: iterar en un orden cache-friendly

Para resolver esto, transponemos la matriz (damos vuelta los indices)

```c++
const int MAXN = 1000;
const int MAXT = 100000;

int N;
int peso[MAXN];
int valor[MAXN];

int dp[MAXN+1][MAXT+1];

int run_mochila() {

  dforn(i, n+1) {
    forn(t, T+1) {
      if (i == n) { dp[i][t] = 0; continue; }
      if (t == 0) { dp[i][t] = 0; continue; }

      // siempre puedo no tomar el objeto
      int r = dp[i+1][t];

      // si me queda suficiente espacio, pruebo agarrar el objeto
      if (t >= peso[i])
        r = max(r, dp[i+1][t-peso[i]] + valor[i]));

      dp[i][t] = r;
    }
  }

  return dp[0][T];
}
```

Esto recorre por filas y por lo tanto hace mejor uso de la cache y el prefetcher. Suele ser muy fácil cambiar un programa que procesa por columnas a uno que procesa por filas, asique está bueno tener esto en cuenta.

## Solución 2: usar dos filas

Otra solución distinta viene de observar tres cosas:

- Si las filas fueran cortas, incluso acceder a la siguiente fila sería amigable con la caché.
- En cada iteración del loop externo solo leemos de la columna `i+1` y escribimos en la columna `i`.
- En módulo 2, `i` siempre es distinto a `i+1`. (En particular `i%2 != (i+1)%2`)

Esto nos permite guardar solo 2 columnas: una de la cual leemos y otra en la cual escribimos. Para implementar esto sin lógica adicional, usamos `i%2` y `(i+1)%2` para alternar entre las columnas.

```c++
const int MAXN = 1000;
const int MAXT = 100000;

int N;
int peso[MAXN];
int valor[MAXN];

int dp[MAXT+1][2];

int run_mochila() {

  dforn(i, n+1) {
    forn(t, T+1) {
      if (i == n) { dp[t][i%2] = 0; continue; }
      if (t == 0) { dp[t][i%2] = 0; continue; }

      // siempre puedo no tomar el objeto
      int r = dp[t][(i+1)%2];

      // si me queda suficiente espacio, pruebo agarrar el objeto
      if (t >= peso[i])
        r = max(r, dp[t-peso[i]][(i+1)%2] + valor[i]));

      dp[t][i%2] = r;
    }
  }

  return dp[T][0%2];
}
```

> Notar que acá volvimos al orden de fila-columna que no era amigable con la caché. Sin embargo ahora las filas son muy chicas, e incluso pasar de una fila a la siguiente es un salto muy corto en memoria. Así, terminamos esquivando el problema de la caché completamente.