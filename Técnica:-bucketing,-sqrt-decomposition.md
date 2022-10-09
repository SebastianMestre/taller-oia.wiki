Se dió una clase virtual el 6 de octubre de 2022

- [Diapositivas](https://raw.githubusercontent.com/SebastianMestre/taller-oia/master/Diapositivas/2022-10-6%20Rangos%20TablaAditiva%20SqrtDecomposition%20Bucketing.pdf)

--------------------

## Idea general

Para responder consultas en rango rápidamente, podemos precalcular la respuesta para bloques de tamaño `K`. Luego, podemos calcular el resultado combinando a lo sumo `N/K` bloques Tomando en cuenta las puntas, tenemos un algoritmo en `O(N/K + K)`. Si se modifica un valor, solo recalculamos el bloque al que pertenece en `O(K)`.

Solemos elegir aproximadamente `K = sqrt(N)`, así ambas operaciones quedan `O(sqrt(N))`

## Implementación de referencia

```c++
int const MAXN = 200000;
int const K = 512; // aproximadamente sqrt(200000)
int const BUCKETS = (MAXN + K - 1) / K;

int A[MAXN];
ll B[BUCKETS];

int n;

void init() {
	forn(i, BUCKETS) B[i] = 0;
	forn(i, n) B[i/K] += A[i];
}

int query(int l, int r) {
	int lb = l/K, rb = r/K, res = 0;
	if (lb == rb) {
		forr(i,l,r) res += A[i];
	} else {
		forr(i,l,(lb+1)*K) res += A[i];
		forr(i,lb+1,rb)    res += B[i];
		forr(i,rb*K,r)     res += A[i];
	}
	return res;
}

void update(int p, int x) {
	int pb = p/K;
	A[p] = x; B[pb] = 0;
	for (int i = 0; i < K; ++i) B[pb] += A[pb*K + i];
}
```