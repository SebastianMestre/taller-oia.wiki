> Esta sección está en construcción

Se dió una clase virtual el 1ro de Septiembre de 2022.

 - [grabación](https://youtu.be/LwBZqpEdem4)
 - [diapositivas](https://raw.githubusercontent.com/SebastianMestre/taller-oia/master/Diapositivas/2022-09-01%20Grafos%20Arboles%20DFS%20BFS%20Dijkstra%20FloodFill.pdf)

# Definiciones

vertices, aristas, grafo dirigido, paralelas, bucles, antiparalelas, subgrafo (recubridor), grafo simple, grafo ponderado, caminos (dirigidos), ciclos (dirigidos), longitud, distancia, grado, conectividad, alcanzabilididad, componentes (fuertemente) conexas, cota sobre aristas

## Árboles

definicion, definiciones equivalentes, hojas y raices, enraizamiento

## DAGs

definicion, conexion con DP (?)

## Planaridad

definición, identidad de euler (?), cotas sobre aristas

# representaciones

## lista de adyacencia

```c++
const int MAXN = ...;
vector<int> grafo[MAXN];

// insertar arista (u->v)  --  O(1)
grafo[u].push_back(v);

// borrar arista (u->v) -- O(grado de u)
// haciendo un for sobre grafo[u]

// visitar vecinos de u  --  O(grado de u)
for (int v : grafo[u])
    visitar(v);
```

Si queremos eliminar aristas rápido, cambiamos la representación. Ojo! vector es bastante más rápido en las otras operaciones.

```c++
const int MAXN = ...;
set<int> grafo[MAXN];

// insertar arista (u->v)  --  O(log(N))
grafo[u].insert(v);

// borrar arista (u->v)  --  O(log(N))
grafo[u].erase(v);

// visitar vecinos de u  --  O(grado de u)
for (int v : grafo[u])
    visitar(v);
```

## matriz de adyacencia

```c++
const int MAXN = ...;
bool grafo[MAXN][MAXN];

// insertar arista (u->v)  --  O(1)
grafo[u][v] = true;

// borrar arista (u->v)  --  O(1)
grafo[u][v] = false;

// visitar vecinos de u  --  O(N)
for (int v = 0; v < N; ++v)
    if (grafo[u][v]) visitar(v);
```

## lista de aristas

```c++
struct arista { int u, int v; };

vector<arista> grafo;

// insertar arista (u->v)  --  O(1)
grafo.push_back({u, v});

// borrar arista (u->v) -- O(M)
// haciendo un for sobre grafo

// visitar vecinos de u  --  O(M)
for (arista e : grafo)
    if (e.u == u) visitar(e.v);
```

Si queremos eliminar aristas rápido, cambiamos la representación. Ojo! vector es bastante más rápido en las otras operaciones.

```c++
struct arista { int u, int v; };
bool operator< (arista a, arista b) { // necesario para poder usar set<arista>
    return make_pair(a.u, a.b) < make_pair(b.u, b.v);
}

set<arista> grafo;

// insertar arista (u->v)  --  O(log(M))
grafo.insert({u, v});

// borrar arista (u->v) -- O(log(M))
grafo.erase({u, v});

// visitar vecinos de u  --  O(M)
for (arista e : grafo)
    if (e.u == u) visitar(e.v);
```

# algoritmos

## recorridos

Un recorrido es un orden de los vértices de un grafo que tiene alguna característica especial

### DFS

recorrido en profundidad

Complejidad: `O(N+M)`

### BFS

recorrido en anchura

Complejidad: `O(N+M)`

### Dijkstra

recorrido en distancia

Complejidad: `O((N+M)*log(M))`

## Varios

### Flood fill

Para separar un grafo en componentes conexas, hacemos una serie de recorridos. Luego de cada recorrido, la componente conexa del vertice origen queda completamente marcada. Aprovechamos esto para no volver a visitarla. Así, terminamos haciendo un recorrido por componente, visitando cada vértice una sola vez.

Complejidad: `O(N+M)`

```c++
int cantidad_de_componentes = 0;
for (int u = 0; u < N; ++u) {
    if (!visitado[u]) {
        dfs(u);
        cantidad_de_componentes++;
    }
}
```