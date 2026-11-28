# welcome!

he iS a graduate student at xidian university, a former competitive progrAmmer, and a tourist in computer world. 

he enjoys exploring the many facets of computer science, with a quarter share of mathematical Blood.

outside of codE, he loves liteRature, anime and music.

**learn more about me: [my blog(wip)](https://isaber.top).**

### inspiration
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


