# sum-sch-yndx
### Задача 1
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, k;
    cin >> n >> k;

    vector<vector<string>> words(26);
    for (int i = 0; i < n; ++i) {
        string s;
        cin >> s;
        words[s[0] - 'a'].push_back(s);
    }

    for (int i = 0; i < 26; ++i) {
        sort(words[i].begin(), words[i].end());
    }

    vector<int> pos(26, 0);

    for (int i = 0; i < k; ++i) {
        string c;
        cin >> c;
        int id = c[0] - 'a';
        cout << words[id][pos[id]] << '\n';
        pos[id]++;
        if (pos[id] == (int)words[id].size()) pos[id] = 0;
    }

    return 0;
}
```

### Задача 2
```cpp
#include <bits/stdc++.h>
using namespace std;

struct DSU {
    vector<int> p, sz, val;

    DSU() {}

    int add() {
        int id = p.size();
        p.push_back(id);
        sz.push_back(1);
        val.push_back(-1);
        return id;
    }

    int find(int v) {
        if (p[v] == v) return v;
        return p[v] = find(p[v]);
    }

    bool unite(int a, int b) {
        a = find(a);
        b = find(b);
        if (a == b) return true;
        if (sz[a] < sz[b]) swap(a, b);
        p[b] = a;
        sz[a] += sz[b];
        if (val[a] != -1 && val[b] != -1 && val[a] != val[b]) return false;
        if (val[a] == -1) val[a] = val[b];
        return true;
    }

    bool set_value(int a, int x) {
        a = find(a);
        if (val[a] != -1 && val[a] != x) return false;
        val[a] = x;
        return true;
    }
};

bool is_number(const string& s) {
    return isdigit(s[0]);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;

    vector<string> a(n), b(n);
    for (int i = 0; i < n; ++i) cin >> a[i];
    for (int i = 0; i < n; ++i) cin >> b[i];

    DSU dsu;
    unordered_map<string, int> id;

    auto get_id = [&](const string& s) -> int {
        auto it = id.find(s);
        if (it != id.end()) return it->second;
        int v = dsu.add();
        id[s] = v;
        return v;
    };

    for (int i = 0; i < n; ++i) {
        bool na = is_number(a[i]);
        bool nb = is_number(b[i]);

        if (na && nb) {
            if (stoi(a[i]) != stoi(b[i])) {
                cout << "NO\n";
                return 0;
            }
        } else if (!na && !nb) {
            int x = get_id(a[i]);
            int y = get_id(b[i]);
            if (!dsu.unite(x, y)) {
                cout << "NO\n";
                return 0;
            }
        } else if (!na && nb) {
            int x = get_id(a[i]);
            int v = stoi(b[i]);
            if (!dsu.set_value(x, v)) {
                cout << "NO\n";
                return 0;
            }
        } else {
            int x = get_id(b[i]);
            int v = stoi(a[i]);
            if (!dsu.set_value(x, v)) {
                cout << "NO\n";
                return 0;
            }
        }
    }

    cout << "YES\n";
    return 0;
}
```

### Задача 3
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;

    vector<pair<ll, ll>> p(n);
    for (int i = 0; i < n; ++i) {
        ll x, y;
        cin >> x >> y;
        p[i] = {llabs(x), llabs(y)};
    }

    sort(p.begin(), p.end());

    vector<pair<ll, ll>> q;
    ll mx = 0;
    for (int i = n - 1; i >= 0; --i) {
        if (p[i].second > mx) {
            q.push_back(p[i]);
            mx = p[i].second;
        }
    }
    reverse(q.begin(), q.end());

    int m = (int)q.size();
    vector<ll> a(m + 1), b(m + 1);
    for (int i = 1; i <= m; ++i) {
        a[i] = q[i - 1].first;
        b[i] = q[i - 1].second;
    }

    const ll INF = (ll)4e18;
    vector<ll> dp(m + 1, INF);
    dp[0] = 0;

    for (int i = 1; i <= m; ++i) {
        for (int j = 1; j <= i; ++j) {
            dp[i] = min(dp[i], dp[j - 1] + 4LL * a[i] * b[j]);
        }
    }

    cout << dp[m] << '\n';
    return 0;
}
```


### Задача 4
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;

    int lim = 1 << m;
    vector<int> pw(m);
    pw[0] = 1;
    for (int i = 1; i < m; ++i) pw[i] = pw[i - 1] * 27;

    vector<vector<int>> subsets(lim);
    for (int mask = 0; mask < lim; ++mask) {
        int sub = mask;
        while (true) {
            subsets[mask].push_back(sub);
            if (sub == 0) break;
            sub = (sub - 1) & mask;
        }
    }

    auto project = [&](int code, int sub) {
        int res = 0;
        for (int i = 0; i < m; ++i) {
            if (sub & (1 << i)) {
                int d = (code / pw[i]) % 27;
                res += d * pw[i];
            }
        }
        return res;
    };

    vector<unordered_map<int, int>> exact_map(lim);

    for (int i = 0; i < n; ++i) {
        string s;
        cin >> s;
        int mask = 0;
        int code = 0;
        for (int j = 0; j < m; ++j) {
            if (s[j] != '?') {
                mask |= 1 << j;
                code += (s[j] - 'a' + 1) * pw[j];
            }
        }
        exact_map[mask][code]++;
    }

    vector<vector<pair<int, int>>> exact(lim);
    for (int mask = 0; mask < lim; ++mask) {
        exact[mask].reserve(exact_map[mask].size());
        for (auto &p : exact_map[mask]) exact[mask].push_back(p);
    }

    vector<vector<vector<pair<int, int>>>> proj(lim, vector<vector<pair<int, int>>>(lim));

    for (int mask = 0; mask < lim; ++mask) {
        for (auto &[code, cnt] : exact[mask]) {
            for (int sub : subsets[mask]) {
                proj[mask][sub].push_back({project(code, sub), cnt});
            }
        }
    }

    for (int mask = 0; mask < lim; ++mask) {
        for (int sub : subsets[mask]) {
            auto &v = proj[mask][sub];
            sort(v.begin(), v.end());
            vector<pair<int, int>> t;
            for (auto &[x, c] : v) {
                if (!t.empty() && t.back().first == x) t.back().second += c;
                else t.push_back({x, c});
            }
            v.swap(t);
        }
    }

    long long ans = 0;

    for (int mask = 0; mask < lim; ++mask) {
        for (auto &[code, cnt] : proj[mask][mask]) {
            ans += 1LL * cnt * (cnt - 1) / 2;
        }
    }

    for (int a = 0; a < lim; ++a) {
        for (int b = a + 1; b < lim; ++b) {
            int inter = a & b;
            auto &v1 = proj[a][inter];
            auto &v2 = proj[b][inter];

            int i = 0, j = 0;
            while (i < (int)v1.size() && j < (int)v2.size()) {
                if (v1[i].first == v2[j].first) {
                    ans += 1LL * v1[i].second * v2[j].second;
                    ++i;
                    ++j;
                } else if (v1[i].first < v2[j].first) {
                    ++i;
                } else {
                    ++j;
                }
            }
        }
    }

    cout << ans << '\n';
    return 0;
}
```


### Задача 5
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

struct Fenwick {
    int n;
    vector<ll> bit;

    Fenwick() {}
    Fenwick(int n) : n(n), bit(n + 1, 0) {}

    void add(int idx, ll val) {
        for (; idx <= n; idx += idx & -idx) bit[idx] += val;
    }

    ll sum(int idx) const {
        ll res = 0;
        for (; idx > 0; idx -= idx & -idx) res += bit[idx];
        return res;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;

    vector<ll> h(n + 1), A(n + 1), B(n + 1);
    vector<ll> valsA, valsB;
    valsA.reserve(n);
    valsB.reserve(n);

    for (int i = 1; i <= n; ++i) {
        cin >> h[i];
        A[i] = h[i] - i;
        B[i] = h[i] + i;
        valsA.push_back(A[i]);
        valsB.push_back(B[i]);
    }

    sort(valsA.begin(), valsA.end());
    valsA.erase(unique(valsA.begin(), valsA.end()), valsA.end());

    sort(valsB.begin(), valsB.end());
    valsB.erase(unique(valsB.begin(), valsB.end()), valsB.end());

    Fenwick cntA((int)valsA.size()), sumA((int)valsA.size());
    Fenwick cntB((int)valsB.size()), sumB((int)valsB.size());

    auto posA = [&](ll x) {
        return (int)(lower_bound(valsA.begin(), valsA.end(), x) - valsA.begin()) + 1;
    };
    auto posB = [&](ll x) {
        return (int)(lower_bound(valsB.begin(), valsB.end(), x) - valsB.begin()) + 1;
    };
    auto prefA = [&](ll x) {
        int p = (int)(upper_bound(valsA.begin(), valsA.end(), x) - valsA.begin());
        return p;
    };
    auto prefB = [&](ll x) {
        int p = (int)(upper_bound(valsB.begin(), valsB.end(), x) - valsB.begin());
        return p;
    };

    ll totalSumA = 0, totalSumB = 0;

    for (int i = 1; i <= n; ++i) {
        cntB.add(posB(B[i]), 1);
        sumB.add(posB(B[i]), B[i]);
        totalSumB += B[i];
    }

    auto count_le = [&](int i, ll y) -> ll {
        ll leftCnt = cntA.sum(prefA(y));
        ll rightCnt = cntB.sum(prefB(y + 2LL * i));
        return leftCnt + rightCnt;
    };

    auto cost = [&](int i, ll y) -> ll {
        ll leftCntLe = cntA.sum(prefA(y));
        ll leftSumLe = sumA.sum(prefA(y));
        ll leftCnt = i;
        ll leftCost = y * leftCntLe - leftSumLe
                    + (totalSumA - leftSumLe) - y * (leftCnt - leftCntLe);

        ll t = y + 2LL * i;
        ll rightCntLe = cntB.sum(prefB(t));
        ll rightSumLe = sumB.sum(prefB(t));
        ll rightCnt = n - i;
        ll rightCost = t * rightCntLe - rightSumLe
                     + (totalSumB - rightSumLe) - t * (rightCnt - rightCntLe);

        return leftCost + rightCost;
    };

    ll ans = (ll)4e18;
    ll need = (n + 1LL) / 2;

    for (int i = 1; i <= n; ++i) {
        cntA.add(posA(A[i]), 1);
        sumA.add(posA(A[i]), A[i]);
        totalSumA += A[i];

        cntB.add(posB(B[i]), -1);
        sumB.add(posB(B[i]), -B[i]);
        totalSumB -= B[i];

        ll lo = -2000000000LL, hi = 2000000000LL;
        while (lo < hi) {
            ll mid = lo + (hi - lo) / 2;
            if (count_le(i, mid) >= need) hi = mid;
            else lo = mid + 1;
        }

        ll y = lo;
        ll lowerBound = max(0LL, (ll)n - 2LL * i + 1);
        if (y < lowerBound) y = lowerBound;

        ans = min(ans, cost(i, y));
    }

    cout << ans << '\n';
    return 0;
}
```
