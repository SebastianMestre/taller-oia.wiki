# Problema

https://es.wikipedia.org/wiki/Criba_de_Erat%C3%B3stenes

# Criba básica en O(N*log(N))

```c++
bool criba[MAXN];
void init_criba() {
  for (int p = 2; p < MAXN; ++p) {
    for (int x = 2*p; x < MAXN; x += p) {
      criba[x] = true;
    }
  }
}

bool es_primo(int x) {
  return !criba[x];
}
```