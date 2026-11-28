# Welcome!

He is a graduate student at Xidian University, a former competitive programmer, and a tourist in computer world. 

He enjoys exploring the many facets of computing, with a quarter share of mathematical blood.

Outside of code, he loves literature, anime and music.

**Learn more about me: [my blog(WIP)](https://isaber.top).**

### Inspiration
```cpp
using ll = long long;
constexpr ll P = 998244353;

ll inverse(ll a) { // 0 < a < P
    ll result = 1;
    for (ll n = P - 2; n; n >>= 1) {
        if (n & 1) result = result * a % P;
        a = a * a % P;
    }
    return result;
}
```


