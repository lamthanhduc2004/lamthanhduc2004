# TỔNG HỢP 22 CÂU — ĐỀ BÀI CHI TIẾT + CODE GỐC (nguyên mẫu, sẵn sàng nộp bài)

> Mỗi câu gồm 2 phần: **Đề bài** (copy nguyên văn từ đề) và **Code** (nguyên văn file gốc
> bạn đã viết — TRRxxxx.cpp — không sửa, không bọc gì thêm). Copy trực tiếp phần code là
> nộp được ngay.

---

## Câu 1 (TRR1001.cpp)

**Đề bài:**
Cho đồ thị vô hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng ma trận kề.

Yêu cầu:
(1) Xác định bậc các đỉnh của G;
(2) Biểu diễn G dưới dạng danh sách cạnh.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa số nguyên dương n không vượt quá 100 là số đỉnh của G.
- Trong n dòng tiếp theo, mỗi dòng chứa n số 0 hoặc 1 mô tả ma trận kề của G.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra một dòng gồm n số tự nhiên tương ứng là bậc của n đỉnh.
- Nếu t = 2 thì ghi ra theo qui cách:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số đỉnh và số cạnh của G.
  + Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) ghi hai số ui, vi là đỉnh đầu và đỉnh cuối của cạnh ei. Các cạnh của G được đánh số theo thứ tự từ điển.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short t, n, matrixAdj[101][101], edges;

inline void solve1() {
    for (short u = 1; u <= n; ++u) {
        short deg = 0;
        for (short v = 1; v <= n; ++v)
            deg += matrixAdj[u][v];
        cout << deg << ' ';
    }
}

inline void solve2() {
    cout << n << ' ' << (edges >> 1) << endl;

    for (short u = 1; u <= n; ++u)
        for (int v = u; v <= n; ++v)
            (matrixAdj[u][v] and (cout << u << ' ' << v << endl));
}

int main() {
    fastio()
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    cin >> t >> n;

    for (short u = 1; u <= n; ++u) {
        for (short v = 1; v <= n; ++v) {
            cin >> matrixAdj[u][v];
            edges += matrixAdj[u][v];
        }
    }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 2 (TRR1002.cpp)

**Đề bài:**
Cho đồ thị vô hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng ma trận kề.

Yêu cầu:
(1) Xác định bậc các đỉnh của G;
(2) Biểu diễn G dưới dạng danh sách kề.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa số nguyên dương n không vượt quá 100 là số đỉnh của G.
- Trong n dòng tiếp theo, mỗi dòng chứa n số 0 hoặc 1 mô tả ma trận kề của G.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra một dòng gồm n số tự nhiên tương ứng là bậc của n đỉnh.
- Nếu t = 2 thì ghi ra theo qui cách:
  + Dòng đầu ghi ra số tự nhiên n là số đỉnh của G.
  + Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) ghi số tự nhiên k là số lượng đỉnh kề với đỉnh i và k số tự nhiên theo thứ tự tăng v1, …, vk là số hiệu các đỉnh kề tương ứng.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n;
short matrixAdj[101][101];

inline void solve1() {
    for (int i = 1; i <= n; ++i) {
        int deg = 0;
        for (int j = 1; j <= n; ++j)
            deg += matrixAdj[i][j];
        cout << deg << ' ';
    }
}

inline void solve2() {
    cout << n << endl;

    for (int i = 1; i <= n; ++i) {
        vector<int> adjVer;
        for (int j = 1; j <= n; ++j)
            if (matrixAdj[i][j])
                adjVer.push_back(j);
        
        cout << adjVer.size() << ' ';
        for (auto v : adjVer)
            cout << v << ' ';
        cout << endl;
    }
}

int main() {
    fastio()
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);
    
    short t;
    cin >> t;

    cin >> n;
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= n; ++j)    
            cin >> matrixAdj[i][j];

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 3 (TRR1003.cpp)

**Đề bài:**
Cho đồ thị vô hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng ma trận kề.

Yêu cầu:
(1) Xác định bậc các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận liên thuộc.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa số nguyên dương n không vượt quá 100 là số đỉnh của G.
- Trong n dòng tiếp theo, mỗi dòng chứa n số 0 hoặc 1 mô tả ma trận kề của G.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra một dòng gồm n số tự nhiên tương ứng là bậc của n đỉnh.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số hàng và số cột của ma trận liên thuộc.
  + Trong n dòng tiếp theo, mỗi dòng ghi m số 0 hoặc 1 mô tả ma trận liên thuộc tìm được. Các cạnh của G được đánh số theo thứ tự từ điển.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n, matrixAdj[101][101];

inline void solve1() {
    for (int i = 1; i <= n; ++i) {
        int deg = 0;
        for (int j = 1; j <= n; ++j)
            deg += matrixAdj[i][j];
        cout << deg << ' ';
    }
}

inline void solve2() {
    vector<pair<int, int>> edges;
    
    for (int i = 1; i <= n; ++i) {
        for (int j = i; j <= n; ++j) {  
            if (matrixAdj[i][j]) {
                edges.emplace_back(i, j);
            }
        }
    }

    int m = edges.size();
    cout << n << ' ' << m << endl;

    vector<vector<int>> incidenceMatrix(n + 1, vector<int>(m, 0));
    
    for (int k = 0; k < m; ++k) {
        int u = edges[k].first, v = edges[k].second;
        incidenceMatrix[u][k] = 1;
        incidenceMatrix[v][k] = 1;
    }

    for (int i = 1; i <= n; ++i) {
        for (int j = 0; j < m; ++j) {
            cout << incidenceMatrix[i][j] << ' ';
        }
        cout << endl;
    }
}

int main() {
    fastio()
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);
    
    short t;
    cin >> t;

    cin >> n;
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= n; ++j)    
            cin >> matrixAdj[i][j];

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 4 (TRR1004.cpp)

**Đề bài:**
Cho đồ thị vô hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách cạnh.

Yêu cầu:
(1) Xác định bậc các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận kề.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên n là số đỉnh và m là số cạnh của G. Trong đó, 1 ≤ n ≤ 100 và 1 ≤ m ≤ n(n-1)/2.
- Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) chứa hai số nguyên ui, vi là đỉnh đầu và đỉnh cuối của cạnh ei. Trong đó, 1 ≤ ui < vi ≤ n.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra một dòng gồm n số tự nhiên tương ứng là bậc của n đỉnh.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra số tự nhiên n là bậc của ma trận kề.
  + Trong n dòng tiếp theo, mỗi dòng ghi n số 0 hoặc 1 mô tả ma trận kề tìm được.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

int n, m;
short matrixAdj[101][101];

inline void solve1() {
    for (int i = 1; i <= n; ++i) {
        int deg = 0;
        for (int j = 1; j <= n; ++j)
            deg += matrixAdj[i][j];
        cout << deg << ' ';
    }
}

void solve2() {
    cout << n << endl;
    for (int i = 1; i <= n; ++i) {
        for (int j = 1; j <= n; ++j)
            cout << matrixAdj[i][j] << ' ';
        cout << endl;
    }
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    int t;
    cin >> t;

    cin >> n >> m;
    for (int i = 1; i <= m; ++i) {
        int u, v;
        cin >> u >> v;
        matrixAdj[u][v] = matrixAdj[v][u] = 1;
    }

    (t == 1 ? solve1 : solve2)();

    return 0;
}
```

---

## Câu 5 (TRR1005.cpp)

**Đề bài:**
Cho đồ thị vô hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách cạnh.

Yêu cầu:
(1) Xác định bậc các đỉnh của G;
(2) Biểu diễn G dưới dạng danh sách kề.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên n là số đỉnh và m là số cạnh của G. Trong đó, 1 ≤ n ≤ 100 và 1 ≤ m ≤ n(n-1)/2.
- Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) chứa hai số nguyên ui, vi là đỉnh đầu và đỉnh cuối của cạnh ei. Trong đó, 1 ≤ ui < vi ≤ n.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra một dòng gồm n số tự nhiên tương ứng là bậc của n đỉnh.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra số tự nhiên n là số đỉnh của G.
  + Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) ghi số tự nhiên k là số lượng đỉnh kề với đỉnh i và k số tự nhiên theo thứ tự tăng v1, …, vk là số hiệu các đỉnh kề tương ứng.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

int n, m;
short matrixAdj[101][101];

inline void solve1() {
    for (int i = 1; i <= n; ++i) {
        int deg = 0;
        for (int j = 1; j <= n; ++j)
            deg += matrixAdj[i][j];
        cout << deg << ' ';
    }
}

inline void solve2() {
    cout << n << endl;

    for (int i = 1; i <= n; ++i) {
        vector<int> adjVer;
        for (int j = 1; j <= n; ++j)
            if (matrixAdj[i][j])
                adjVer.push_back(j);
        
        cout << adjVer.size() << ' ';
        for (auto v : adjVer)
            cout << v << ' ';
        cout << endl;
    }
}

int main() {
    fastio()
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);
    
    short t;
    cin >> t;

    cin >> n >> m;
    for (int i = 1; i <= m; ++i) {
        int u, v;
        cin >> u >> v;
        matrixAdj[u][v] = matrixAdj[v][u] = 1;
    }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 6 (TRR1006.cpp)

**Đề bài:**
Cho đồ thị vô hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách cạnh.

Yêu cầu:
(1) Xác định bậc các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận liên thuộc.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên n là số đỉnh và m là số cạnh của G. Trong đó, 1 ≤ n ≤ 100 và 1 ≤ m ≤ n(n-1)/2.
- Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) chứa hai số nguyên ui, vi là đỉnh đầu và đỉnh cuối của cạnh ei. Trong đó, 1 ≤ ui < vi ≤ n; Các cạnh của G được liệt kê theo thứ tự từ điển.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra một dòng gồm n số tự nhiên tương ứng là bậc của n đỉnh.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số hàng và số cột của ma trận liên thuộc.
  + Trong n dòng tiếp theo, mỗi dòng ghi m số 0 hoặc 1 mô tả ma trận liên thuộc tìm được. Các cạnh của G được đánh số theo thứ tự từ điển.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

int n, m;
short matrixAdj[101][101];

inline void solve1() {
    for (int i = 1; i <= n; ++i) {
        int deg = 0;
        for (int j = 1; j <= n; ++j)
            deg += matrixAdj[i][j];
        cout << deg << ' ';
    }
}

inline void solve2() {
    vector<pair<int, int>> edges;
    
    for (int i = 1; i <= n; ++i) 
        for (int j = i; j <= n; ++j) 
            if (matrixAdj[i][j]) 
                edges.emplace_back(i, j);

    int m = edges.size();
    cout << n << ' ' << m << endl;

    vector<vector<int>> incidenceMatrix(n + 1, vector<int>(m, 0));
    
    for (int k = 0; k < m; ++k) {
        auto [u, v] = edges[k];
        incidenceMatrix[u][k] = 1;
        incidenceMatrix[v][k] = 1;
    }

    for (int i = 1; i <= n; ++i) {
        for (int j = 0; j < m; ++j) {
            cout << incidenceMatrix[i][j] << ' ';
        }
        cout << endl;
    }
}

int main() {
    fastio()
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);
    
    short t;
    cin >> t;

    cin >> n >> m;
    for (int i = 1; i <= m; ++i) {
        int u, v;
        cin >> u >> v;
        matrixAdj[u][v] = matrixAdj[v][u] = 1;
    }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 7 (TRR1007.cpp)

**Đề bài:**
Cho đồ thị vô hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách kề.

Yêu cầu:
(1) Xác định bậc các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận kề.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên n là số đỉnh của G. Trong đó, 1 ≤ n ≤ 100.
- Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) chứa số tự nhiên k là số lượng đỉnh kề với đỉnh i và k số tự nhiên theo thứ tự tăng v1, …, vk là số hiệu các đỉnh kề tương ứng.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra một dòng gồm n số tự nhiên tương ứng là bậc của n đỉnh.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra số tự nhiên n là bậc của ma trận kề.
  + Trong n dòng tiếp theo, mỗi dòng ghi n số 0 hoặc 1 mô tả ma trận kề tìm được.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n, matrixAdj[101][101];

inline void solve1() {
    for (int u = 1; u <= n; ++u) {
        int deg = 0;
        for (int v = 1; v <= n; ++v)
            deg += matrixAdj[u][v];
        cout << deg << ' ';
    }
}

void solve2() {
    cout << n << endl;
    for (int u = 1; u <= n; ++u) {
        for (int v = 1; v <= n; ++v)
            cout << matrixAdj[u][v] << ' ';
        cout << endl;
    }
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    int t;
    cin >> t;

    cin >> n;
    for (int u = 1; u <= n; ++u) {
        string str, ver;
        getline(cin >> ws, str);
        stringstream ss(str);
        ss >> ver;
        while (ss >> ver) {
            int v = stoi(ver);
            matrixAdj[u][v] = matrixAdj[v][u] = 1;
        }
    }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 8 (TRR1008.cpp)

**Đề bài:**
Cho đồ thị vô hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách kề.

Yêu cầu:
(1) Xác định bậc các đỉnh của G;
(2) Biểu diễn G dưới dạng danh sách cạnh.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên n là số đỉnh của G. Trong đó, 1 ≤ n ≤ 100.
- Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) chứa số tự nhiên k là số lượng đỉnh kề với đỉnh i và k số tự nhiên theo thứ tự tăng v1, …, vk là số hiệu các đỉnh kề tương ứng.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra một dòng gồm n số tự nhiên tương ứng là bậc của n đỉnh.
- Nếu t = 2 thì ghi ra theo qui cách:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số đỉnh và số cạnh của G.
  + Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) ghi hai số ui, vi là đỉnh đầu và đỉnh cuối của cạnh ei. Các cạnh của G được đánh số theo thứ tự từ điển.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n, matrixAdj[101][101];

inline void solve1() {
    for (int u = 1; u <= n; ++u) {
        int deg = 0;
        for (int v = 1; v <= n; ++v)
            deg += matrixAdj[u][v];
        cout << deg << ' ';
    }
}

void solve2() {
    short edgeCount = 0;
    for (short i = 1; i < n; ++i)
        for (short j = i + 1; j <= n; ++j)
            edgeCount += matrixAdj[i][j];

    cout << n << " " << edgeCount << '\n';
    for (short i = 1; i < n; ++i)
        for (short j = i + 1; j <= n; ++j)
            if (matrixAdj[i][j]) cout << i << " " << j << '\n';
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    int t;
    cin >> t;

    cin >> n;
    for (int u = 1; u <= n; ++u) {
        string str, ver;
        getline(cin >> ws, str);
        stringstream ss(str);
        ss >> ver;
        while (ss >> ver) {
            int v = stoi(ver);
            matrixAdj[u][v] = matrixAdj[v][u] = 1;
        }
    }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 9 (TRR1009.cpp)

**Đề bài:**
Cho đồ thị vô hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách kề.

Yêu cầu:
(1) Xác định bậc các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận liên thuộc.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên n là số đỉnh của G. Trong đó, 1 ≤ n ≤ 100.
- Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) chứa số tự nhiên k là số lượng đỉnh kề với đỉnh i và k số tự nhiên theo thứ tự tăng v1, …, vk là số hiệu các đỉnh kề tương ứng.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra một dòng gồm n số tự nhiên tương ứng là bậc của n đỉnh.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số hàng và số cột của ma trận liên thuộc.
  + Trong n dòng tiếp theo, mỗi dòng ghi m số 0 hoặc 1 mô tả ma trận liên thuộc tìm được. Các cạnh của G được đánh số theo thứ tự từ điển.

> ⚠️ **LƯU Ý QUAN TRỌNG:** File gốc bên dưới có 2 dòng `freopen` đang bị **comment**. Nếu nộp
> nguyên trạng, chương trình sẽ chờ nhập từ bàn phím vô hạn (Time Limit Exceeded) vì không
> đọc file `DT.INP`/`DT.OUT`. **Nhớ bỏ comment 2 dòng đó trước khi nộp** (xoá dấu `//`).

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n, matrixAdj[101][101];

inline void solve1() {
    for (int i = 1; i <= n; ++i) {
        int deg = 0;
        for (int j = 1; j <= n; ++j)
            deg += matrixAdj[i][j];
        cout << deg << ' ';
    }
}

inline void solve2() {
    vector<pair<int, int>> edges;
    
    for (int i = 1; i <= n; ++i) 
        for (int j = i; j <= n; ++j) 
            if (matrixAdj[i][j]) 
                edges.emplace_back(i, j);

    int m = edges.size();
    cout << n << ' ' << m << endl;

    vector<vector<int>> incidenceMatrix(n + 1, vector<int>(m, 0));
    
    for (int k = 0; k < m; ++k) {
        auto [u, v] = edges[k];
        incidenceMatrix[u][k] = 1;
        incidenceMatrix[v][k] = 1;
    }

    for (int i = 1; i <= n; ++i) {
        for (int j = 0; j < m; ++j) 
            cout << incidenceMatrix[i][j] << ' ';
        cout << endl;
    }
}

int main() {
    fastio()
    // freopen("DT.INP", "r", stdin);
    // freopen("DT.OUT", "w", stdout);
    
    short t;
    cin >> t;

    cin >> n;
    for (int u = 1; u <= n; ++u) {
        string str, ver;
        getline(cin >> ws, str);
        stringstream ss(str);
        ss >> ver;
        while (ss >> ver) {
            int v = stoi(ver);
            matrixAdj[u][v] = matrixAdj[v][u] = 1;
        }
    }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 10 (TRR1010.cpp)

**Đề bài:**
Cho đồ thị vô hướng có trọng số G = (V, E) gồm n đỉnh biểu diễn dưới dạng ma trận trọng số.

Yêu cầu:
(1) Xác định bậc các đỉnh của G;
(2) Biểu diễn G dưới dạng danh sách cạnh với trọng số.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa số nguyên dương n không vượt quá 100 là số đỉnh của G.
- Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) chứa n số tự nhiên c[i][j] (1 ≤ j ≤ n) mô tả ma trận trọng số của G. Trong đó, với hai đỉnh i, j (i khác j) có cạnh nối thì 0 < c[i][j] ≤ 50, nếu không có cạnh nối thì c[i][j] = 10000 và c[i][i] = 0.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra một dòng gồm n số tự nhiên tương ứng là bậc của n đỉnh.
- Nếu t = 2 thì ghi ra theo qui cách:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số đỉnh và số cạnh của G.
  + Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) ghi ba số ui, vi, wi là đỉnh đầu, đỉnh cuối và trọng số của cạnh ei. Các cạnh của G được đánh số theo thứ tự từ điển.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

int n, matrixAdj[101][101];

inline void solve1() {
    for (int i = 1; i <= n; ++i) {
        int deg = 0;
        for (int j = 1; j <= n; ++j)
            deg += !!matrixAdj[i][j];
        cout << deg << ' ';
    }
}

void solve2() {
    short edgeCount = 0;
    for (short i = 1; i < n; ++i)
        for (short j = i + 1; j <= n; ++j)
            edgeCount += !!matrixAdj[i][j];

    cout << n << " " << edgeCount << '\n';
    for (short i = 1; i < n; ++i)
        for (short j = i + 1; j <= n; ++j)
            if (matrixAdj[i][j]) cout << i << " " << j << " " << matrixAdj[i][j] << '\n';
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    int t;
    cin >> t;

    cin >> n;
    for (int u = 1; u <= n; ++u) {
        for (int v = 1; v <= n; ++v) {
            cin >> matrixAdj[u][v];
            if (matrixAdj[u][v] == 10000) matrixAdj[u][v] = 0;
        }
    }
    
    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 11 (TRR1011.cpp)

**Đề bài:**
Cho đồ thị vô hướng có trọng số G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách cạnh với trọng số.

Yêu cầu:
(1) Xác định bậc các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận trọng số.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên dương n và m là số đỉnh và số cạnh của G, n ≤ 100 và 1 ≤ m ≤ n(n-1)/2.
- Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) chứa ba số ui, vi, wi là đỉnh đầu, đỉnh cuối và trọng số của cạnh ei. Trong đó, 1 ≤ ui < vi ≤ n và 1 ≤ wi ≤ 50.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra một dòng gồm n số tự nhiên tương ứng là bậc của n đỉnh.
- Nếu t = 2 thì ghi ra theo qui cách:
  + Dòng đầu ghi ra số tự nhiên n là số đỉnh của G.
  + Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) chứa n số tự nhiên c[i][j] (1 ≤ j ≤ n) mô tả ma trận trọng số của G. Trong đó, với hai đỉnh i, j (i khác j) có cạnh nối thì 0 < c[i][j] ≤ 50, nếu không có cạnh nối thì c[i][j] = 10000 và c[i][i] = 0.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

int n, m, matrixAdj[101][101];

void solve1() {
    for (int u = 1; u <= n; ++u) {
        int deg = 0;
        for (int v = 1; v <= n; ++v)
            deg += !!matrixAdj[u][v];
        cout << deg << ' ';
    }
}

void solve2() {
    cout << n << endl;
    
    for (int u = 1; u <= n; ++u) {
        for (int v = 1; v <= n; ++v) {
            if (u == v) cout << 0 << ' ';
            else if (!!matrixAdj[u][v]) cout << matrixAdj[u][v] << ' ';
            else cout << 10000 << ' ';
        }
        cout << endl;
    }
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    int t;
    cin >> t;

    cin >> n >> m;
    for (int i = 1; i <= m; ++i) {
        int u, v, c;
        cin >> u >> v >> c;
        matrixAdj[u][v] = matrixAdj[v][u] = c;
    }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 12 (TRR1012.cpp)

**Đề bài:**
Cho đồ thị có hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng ma trận kề.

Yêu cầu:
(1) Xác định bán bậc vào (deg-) và bán bậc ra (deg+) các đỉnh của G;
(2) Biểu diễn G dưới dạng danh sách cạnh.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa số nguyên dương n không vượt quá 100 là số đỉnh của G.
- Trong n dòng tiếp theo, mỗi dòng chứa n số 0 hoặc 1 mô tả ma trận kề của G.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra n dòng, trong đó dòng thứ i (1 ≤ i ≤ n) ghi hai số tự nhiên deg- và deg+ tương ứng là bán bậc vào và ra của đỉnh i.
- Nếu t = 2 thì ghi ra theo qui cách:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số đỉnh và số cạnh của G.
  + Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) ghi hai số ui, vi là đỉnh đầu và đỉnh cuối của cạnh ei. Các cạnh của G được đánh số theo thứ tự từ điển.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n, matrixAdj[101][101], edges;

void solve1() {
    for (int u = 1; u <= n; ++u) {
        int out_deg = 0, in_deg = 0;
        for (int v = 1; v <= n; ++v) {
            out_deg += matrixAdj[u][v];
            in_deg  += matrixAdj[v][u]; 
        }
        cout << in_deg << ' ' << out_deg << endl;
    }  
}

void solve2() {
    cout << n << ' ' << edges << endl;

    for (int u = 1; u <= n; ++u)
        for (int v = 1; v <= n; ++v)
            matrixAdj[u][v] && (cout << u << ' ' << v << endl);
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    int t;
    cin >> t;

    cin >> n;
    for (int u = 1; u <= n; ++u)
        for (int v = 1; v <= n; ++v) {
            cin >> matrixAdj[u][v];
            edges += matrixAdj[u][v];
        }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 13 (TRR1013.cpp)

**Đề bài:**
Cho đồ thị có hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng ma trận kề.

Yêu cầu:
(1) Xác định bán bậc vào (deg-) và bán bậc ra (deg+) các đỉnh của G;
(2) Biểu diễn G dưới dạng danh sách kề.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa số nguyên dương n không vượt quá 100 là số đỉnh của G.
- Trong n dòng tiếp theo, mỗi dòng chứa n số 0 hoặc 1 mô tả ma trận kề của G.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra n dòng, trong đó dòng thứ i (1 ≤ i ≤ n) ghi hai số tự nhiên deg- và deg+ tương ứng là bán bậc vào và ra của đỉnh i.
- Nếu t = 2 thì ghi ra theo qui cách:
  + Dòng đầu ghi ra số tự nhiên n là số đỉnh của G.
  + Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) ghi số tự nhiên k là số lượng đỉnh kề với đỉnh i và k số tự nhiên theo thứ tự tăng v1, …, vk là số hiệu các đỉnh kề tương ứng.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n, matrixAdj[101][101], edges;

void solve1() {
    for (int u = 1; u <= n; ++u) {
        int out_deg = 0, in_deg = 0;
        for (int v = 1; v <= n; ++v) {
            out_deg += matrixAdj[u][v];
            in_deg  += matrixAdj[v][u]; 
        }
        cout << in_deg << ' ' << out_deg << endl;
    }  
}

void solve2() {
    cout << n << endl;

    for (int u = 1; u <= n; ++u) {
        int edges = 0;
        for (int v = 1; v <= n; ++v)
            edges += matrixAdj[u][v];

        cout << edges << ' ';
        for (int v = 1; v <= n; ++v)
            matrixAdj[u][v] && (cout << v << ' ');

        cout << endl;
    }
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    int t;
    cin >> t;

    cin >> n;
    for (int u = 1; u <= n; ++u)
        for (int v = 1; v <= n; ++v) {
            cin >> matrixAdj[u][v];
            edges += matrixAdj[u][v];
        }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 14 (TRR1014.cpp)

**Đề bài:**
Cho đồ thị có hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng ma trận kề.

Yêu cầu:
(1) Xác định bán bậc vào (deg-) và bán bậc ra (deg+) các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận liên thuộc.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa số nguyên dương n không vượt quá 100 là số đỉnh của G.
- Trong n dòng tiếp theo, mỗi dòng chứa n số 0 hoặc 1 mô tả ma trận kề của G.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra n dòng, trong đó dòng thứ i (1 ≤ i ≤ n) ghi hai số tự nhiên deg- và deg+ tương ứng là bán bậc vào và ra của đỉnh i.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số hàng và số cột của ma trận liên thuộc.
  + Trong n dòng tiếp theo, mỗi dòng ghi m số 0, 1 hoặc -1 mô tả ma trận liên thuộc tìm được. Các cạnh của G được đánh số theo thứ tự từ điển.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n, matrixAdj[101][101], edges;

void solve1() {
    for (int u = 1; u <= n; ++u) {
        int out_deg = 0, in_deg = 0;
        for (int v = 1; v <= n; ++v) {
            out_deg += matrixAdj[u][v];
            in_deg  += matrixAdj[v][u]; 
        }
        cout << in_deg << ' ' << out_deg << endl;
    }  
}

void solve2() {
    vector<pair<int, int>> edgeList;
    for (int u = 1; u <= n; ++u) 
        for (int v = 1; v <= n; ++v) 
            if (matrixAdj[u][v]) 
                edgeList.emplace_back(u, v);

    int m = edgeList.size();
    vector<vector<int>> incidenceMatrix(n + 1, vector<int>(m + 1, 0));

    for (int i = 1; i <= m; ++i) {
        auto [u, v] = edgeList[i - 1];
        incidenceMatrix[u][i] = 1;
        incidenceMatrix[v][i] = -1;
    }

    cout << n << " " << m << endl;
    for (int u = 1; u <= n; ++u) {
        for (int v = 1; v <= m; ++v) 
            cout << incidenceMatrix[u][v] << " ";
        cout << endl;
    }
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    int t;
    cin >> t;

    cin >> n;
    for (int u = 1; u <= n; ++u)
        for (int v = 1; v <= n; ++v) {
            cin >> matrixAdj[u][v];
            edges += matrixAdj[u][v];
        }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 15 (TRR1015.cpp)

**Đề bài:**
Cho đồ thị có hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách cạnh.

Yêu cầu:
(1) Xác định bán bậc vào (deg-) và bán bậc ra (deg+) các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận kề.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên n là số đỉnh và m là số cạnh của G. Trong đó, 1 ≤ n ≤ 100 và 1 ≤ m ≤ n(n-1)/2.
- Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) chứa hai số nguyên ui, vi là đỉnh đầu và đỉnh cuối của cạnh ei. Trong đó, 1 ≤ ui < vi ≤ n.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra n dòng, trong đó dòng thứ i (1 ≤ i ≤ n) ghi hai số tự nhiên deg- và deg+ tương ứng là bán bậc vào và ra của đỉnh i.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra số tự nhiên n là bậc của ma trận kề.
  + Trong n dòng tiếp theo, mỗi dòng ghi n số 0 hoặc 1 mô tả ma trận kề tìm được.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

int n, m;
short matrixAdj[101][101];

void solve1() {
    for (int u = 1; u <= n; ++u) {
        int in_deg = 0, out_deg = 0;
        for (int v = 1; v <= n; ++v) {
            in_deg += matrixAdj[v][u];
            out_deg += matrixAdj[u][v];
        }
        cout << in_deg << ' ' << out_deg << endl;
    }
}

void solve2() {
    cout << n << endl;
    for (int u = 1; u <= n; ++u) {
        for (int v = 1; v <= n; ++v)
            cout << matrixAdj[u][v] << ' ';
        cout << endl;
    }
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    int t;
    cin >> t;

    cin >> n >> m;
    for (int i = 1; i <= m; ++i) {
        int u, v;
        cin >> u >> v;
        matrixAdj[u][v] = 1;
    }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 16 (TRR1016.cpp)

**Đề bài:**
Cho đồ thị có hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách cạnh.

Yêu cầu:
(1) Xác định bán bậc vào (deg-) và bán bậc ra (deg+) các đỉnh của G;
(2) Biểu diễn G dưới dạng danh sách kề.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên n là số đỉnh và m là số cạnh của G. Trong đó, 1 ≤ n ≤ 100 và 1 ≤ m ≤ n(n-1)/2.
- Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) chứa hai số nguyên ui, vi là đỉnh đầu và đỉnh cuối của cạnh ei. Trong đó, 1 ≤ ui < vi ≤ n.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra n dòng, trong đó dòng thứ i (1 ≤ i ≤ n) ghi hai số tự nhiên deg- và deg+ tương ứng là bán bậc vào và ra của đỉnh i.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra số tự nhiên n là số đỉnh của G.
  + Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) ghi số tự nhiên k là số lượng đỉnh kề với đỉnh i và k số tự nhiên theo thứ tự tăng v1, …, vk là số hiệu các đỉnh kề tương ứng.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

int n, m;
short matrixAdj[101][101];

void solve1() {
    for (int u = 1; u <= n; ++u) {
        int in_deg = 0, out_deg = 0;
        for (int v = 1; v <= n; ++v) {
            in_deg += matrixAdj[v][u];
            out_deg += matrixAdj[u][v];
        }
        cout << in_deg << ' ' << out_deg << endl;
    }
}

void solve2() {
    cout << n << endl;
    for (int u = 1; u <= n; ++u) {
        int edges = 0;
        for (int v = 1; v <= n; ++v)
            edges += matrixAdj[u][v];
        
        cout << edges << ' ';
        for (int v = 1; v <= n; ++v)
            matrixAdj[u][v] && (cout << v << ' ');
        cout << endl;
    }
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    int t;
    cin >> t;

    cin >> n >> m;
    for (int i = 1; i <= m; ++i) {
        int u, v;
        cin >> u >> v;
        matrixAdj[u][v] = 1;
    }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 17 (TRR1017.cpp)

**Đề bài:**
Cho đồ thị có hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách cạnh.

Yêu cầu:
(1) Xác định bán bậc vào (deg-) và bán bậc ra (deg+) các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận liên thuộc.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên n là số đỉnh và m là số cạnh của G. Trong đó, 1 ≤ n ≤ 100 và 1 ≤ m ≤ n(n-1)/2.
- Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) chứa hai số nguyên ui, vi là đỉnh đầu và đỉnh cuối của cạnh ei. Trong đó, 1 ≤ ui < vi ≤ n.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra n dòng, trong đó dòng thứ i (1 ≤ i ≤ n) ghi hai số tự nhiên deg- và deg+ tương ứng là bán bậc vào và ra của đỉnh i.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số hàng và số cột của ma trận liên thuộc.
  + Trong n dòng tiếp theo, mỗi dòng ghi m số 0, 1 hoặc -1 mô tả ma trận liên thuộc tìm được. Các cạnh của G được đánh số theo thứ tự từ điển.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

int n, m;
short matrixAdj[101][101];

void solve1() {
    for (int u = 1; u <= n; ++u) {
        int in_deg = 0, out_deg = 0;
        for (int v = 1; v <= n; ++v) {
            in_deg += matrixAdj[v][u];
            out_deg += matrixAdj[u][v];
        }
        cout << in_deg << ' ' << out_deg << endl;
    }
}

void solve2() {
    vector<pair<int, int>> edgeList;
    for (int u = 1; u <= n; ++u) 
        for (int v = 1; v <= n; ++v) 
            if (matrixAdj[u][v]) 
                edgeList.emplace_back(u, v);

    int m = edgeList.size();
    vector<vector<int>> incidenceMatrix(n + 1, vector<int>(m + 1, 0));

    for (int i = 1; i <= m; ++i) {
        auto [u, v] = edgeList[i - 1];
        incidenceMatrix[u][i] = 1;
        incidenceMatrix[v][i] = -1;
    }

    cout << n << " " << m << endl;
    for (int u = 1; u <= n; ++u) {
        for (int v = 1; v <= m; ++v) 
            cout << incidenceMatrix[u][v] << " ";
        cout << endl;
    }
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    int t;
    cin >> t;

    cin >> n >> m;
    for (int i = 1; i <= m; ++i) {
        int u, v;
        cin >> u >> v;
        matrixAdj[u][v] = 1;
    }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 18 (TRR1018.cpp)

**Đề bài:**
Cho đồ thị có hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách kề.

Yêu cầu:
(1) Xác định bán bậc vào (deg-) và bán bậc ra (deg+) các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận kề.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên n là số đỉnh của G. Trong đó, 1 ≤ n ≤ 100.
- Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) chứa số tự nhiên k là số lượng đỉnh kề với đỉnh i và k số tự nhiên theo thứ tự tăng v1, …, vk là số hiệu các đỉnh kề tương ứng.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra n dòng, trong đó dòng thứ i (1 ≤ i ≤ n) ghi hai số tự nhiên deg- và deg+ tương ứng là bán bậc vào và ra của đỉnh i.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra số tự nhiên n là bậc của ma trận kề.
  + Trong n dòng tiếp theo, mỗi dòng ghi n số 0 hoặc 1 mô tả ma trận kề tìm được.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n, matrixAdj[101][101];

void solve1() {
    for (short u = 1; u <= n; ++u) {
        short in_deg = 0, out_deg = 0;
        for (short v = 1; v <= n; ++v) {
            in_deg += matrixAdj[v][u];
            out_deg += matrixAdj[u][v];
        }
        cout << in_deg << ' ' << out_deg << endl;
    }
}

void solve2() {
    cout << n << endl;
    for (short u = 1; u <= n; ++u) {
        for (short v = 1; v <= n; ++v)
            cout << matrixAdj[u][v] << ' ';
        cout << endl;
    }
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    short t;
    cin >> t;

    cin >> n;
    for (short u = 1; u <= n; ++u) {
        string str, ver;
        getline(cin >> ws, str);
        stringstream ss(str);
        ss >> ver;
        while (ss >> ver) {
            short v = stoi(ver);
            matrixAdj[u][v] = 1;
        }
    }
    
    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 19 (TRR1019.cpp)

**Đề bài:**
Cho đồ thị có hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách kề.

Yêu cầu:
(1) Xác định bán bậc vào (deg-) và bán bậc ra (deg+) các đỉnh của G;
(2) Biểu diễn G dưới dạng danh sách cạnh.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa số nguyên n là số đỉnh của G. Trong đó, 1 ≤ n ≤ 100.
- Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) chứa số tự nhiên k là số lượng đỉnh kề với đỉnh i và k số tự nhiên theo thứ tự tăng v1, …, vk là số hiệu các đỉnh kề tương ứng.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra n dòng, trong đó dòng thứ i (1 ≤ i ≤ n) ghi hai số tự nhiên deg- và deg+ tương ứng là bán bậc vào và ra của đỉnh i.
- Nếu t = 2 thì ghi ra theo qui cách:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số đỉnh và số cạnh của G.
  + Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) ghi hai số ui, vi là đỉnh đầu và đỉnh cuối của cạnh ei. Các cạnh của G được đánh số theo thứ tự từ điển.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n, matrixAdj[101][101], edges;

void solve1() {
    for (short u = 1; u <= n; ++u) {
        short in_deg = 0, out_deg = 0;
        for (short v = 1; v <= n; ++v) {
            in_deg += matrixAdj[v][u];
            out_deg += matrixAdj[u][v];
        }
        cout << in_deg << ' ' << out_deg << endl;
    }
}

void solve2() {
    cout << n << ' ' << edges << endl;
    for (int u = 1; u <= n; ++u) 
        for (int v = 1; v <= n; ++v)
            matrixAdj[u][v] && (cout << u << ' ' << v << endl);
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    short t;
    cin >> t;

    cin >> n;
    for (short u = 1; u <= n; ++u) {
        string str, ver;
        getline(cin >> ws, str);
        stringstream ss(str);
        ss >> ver;
        while (ss >> ver) {
            short v = stoi(ver);
            matrixAdj[u][v] = 1;
            ++edges;
        }
    }
    
    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 20 (TRR1020.cpp)

**Đề bài:**
Cho đồ thị có hướng G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách kề.

Yêu cầu:
(1) Xác định bán bậc vào (deg-) và bán bậc ra (deg+) các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận liên thuộc.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa số nguyên n là số đỉnh của G. Trong đó, 1 ≤ n ≤ 100.
- Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) chứa số tự nhiên k là số lượng đỉnh kề với đỉnh i và k số tự nhiên theo thứ tự tăng v1, …, vk là số hiệu các đỉnh kề tương ứng.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra n dòng, trong đó dòng thứ i (1 ≤ i ≤ n) ghi hai số tự nhiên deg- và deg+ tương ứng là bán bậc vào và ra của đỉnh i.
- Nếu t = 2 thì ghi ra n+1 dòng:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số hàng và số cột của ma trận liên thuộc.
  + Trong n dòng tiếp theo, mỗi dòng ghi m số 0, 1 hoặc -1 mô tả ma trận liên thuộc tìm được. Các cạnh của G được đánh số theo thứ tự từ điển.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n, matrixAdj[101][101];

void solve1() {
    for (short u = 1; u <= n; ++u) {
        short in_deg = 0, out_deg = 0;
        for (short v = 1; v <= n; ++v) {
            in_deg += matrixAdj[v][u];
            out_deg += matrixAdj[u][v];
        }
        cout << in_deg << ' ' << out_deg << endl;
    }
}

void solve2() {
    vector<pair<int, int>> edgeList;
    for (int u = 1; u <= n; ++u) 
        for (int v = 1; v <= n; ++v) 
            if (matrixAdj[u][v]) 
                edgeList.emplace_back(u, v);

    int m = edgeList.size();
    vector<vector<int>> incidenceMatrix(n + 1, vector<int>(m + 1, 0));

    for (int i = 1; i <= m; ++i) {
        auto [u, v] = edgeList[i - 1];
        incidenceMatrix[u][i] = 1;
        incidenceMatrix[v][i] = -1;
    }

    cout << n << " " << m << endl;
    for (int u = 1; u <= n; ++u) {
        for (int v = 1; v <= m; ++v) 
            cout << incidenceMatrix[u][v] << " ";
        cout << endl;
    }
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    short t;
    cin >> t;

    cin >> n;
    for (short u = 1; u <= n; ++u) {
        string str, ver;
        getline(cin >> ws, str);
        stringstream ss(str);
        ss >> ver;
        while (ss >> ver) {
            short v = stoi(ver);
            matrixAdj[u][v] = 1;
        }
    }
    
    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 21 (TRR1021.cpp)

**Đề bài:**
Cho đồ thị có hướng có trọng số G = (V, E) gồm n đỉnh biểu diễn dưới dạng ma trận trọng số.

Yêu cầu:
(1) Xác định bán bậc vào (deg-) và bán bậc ra (deg+) các đỉnh của G;
(2) Biểu diễn G dưới dạng danh sách cạnh với trọng số.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa số nguyên dương n không vượt quá 100 là số đỉnh của G.
- Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) chứa n số tự nhiên c[i][j] (1 ≤ j ≤ n) mô tả ma trận trọng số của G. Trong đó, với hai đỉnh i, j (i khác j) có cạnh nối thì 0 < c[i][j] ≤ 50, nếu không có cạnh nối thì c[i][j] = 10000 và c[i][i] = 0.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra n dòng, trong đó dòng thứ i (1 ≤ i ≤ n) ghi hai số tự nhiên deg- và deg+ tương ứng là bán bậc vào và ra của đỉnh i.
- Nếu t = 2 thì ghi ra theo qui cách:
  + Dòng đầu ghi ra hai số tự nhiên n và m là số đỉnh và số cạnh của G.
  + Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) ghi ba số ui, vi, wi là đỉnh đầu, đỉnh cuối và trọng số của cạnh ei. Các cạnh của G được đánh số theo thứ tự từ điển.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

short n, matrixAdj[101][101], edges;

void solve1() {
    for (short u = 1; u <= n; ++u) {
        short in_deg = 0, out_deg = 0;
        for (short v = 1; v <= n; ++v) {
            in_deg += !!matrixAdj[v][u];
            out_deg += !!matrixAdj[u][v];
        }
        cout << in_deg << ' ' << out_deg << endl;
    }
}

void solve2() {
    cout << n << ' ' << edges << endl;
    for (int u = 1; u <= n; ++u) 
        for (int v = 1; v <= n; ++v) 
            (matrixAdj[u][v]) && (cout << u << ' ' << v << ' ' << matrixAdj[u][v] << endl); 
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    short t;
    cin >> t;

    cin >> n;
    for (short u = 1; u <= n; ++u) {
        for (short v = 1; v <= n; ++v) {
            cin >> matrixAdj[u][v];
            if (matrixAdj[u][v] == 10000) matrixAdj[u][v] &= 0x00;
            edges += !!matrixAdj[u][v];
        }
    }
    
    (t == 1 ? solve1 : solve2)();
    return 0;
}
```

---

## Câu 22 (TRR1022.cpp)

**Đề bài:**
Cho đồ thị có hướng có trọng số G = (V, E) gồm n đỉnh biểu diễn dưới dạng danh sách cạnh với trọng số.

Yêu cầu:
(1) Xác định bán bậc vào (deg-) và bán bậc ra (deg+) các đỉnh của G;
(2) Biểu diễn G dưới dạng ma trận trọng số.

Dữ liệu: Vào từ tệp DT.INP:
- Dòng đầu chứa số nguyên dương t nhận giá trị 1 hoặc 2.
- Dòng thứ hai chứa hai số nguyên dương n và m là số đỉnh và số cạnh của G, n ≤ 100 và 1 ≤ m ≤ n(n-1)/2.
- Trong m dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ m) chứa ba số ui, vi, wi là đỉnh đầu, đỉnh cuối và trọng số của cạnh ei. Trong đó, 1 ≤ ui < vi ≤ n và 1 ≤ wi ≤ 50.

Kết quả: Ghi ra tệp DT.OUT:
- Nếu t = 1 thì ghi ra n dòng, trong đó dòng thứ i (1 ≤ i ≤ n) ghi hai số tự nhiên deg- và deg+ tương ứng là bán bậc vào và ra của đỉnh i.
- Nếu t = 2 thì ghi ra theo qui cách:
  + Dòng đầu ghi ra số tự nhiên n là số đỉnh của G.
  + Trong n dòng tiếp theo, mỗi dòng thứ i (1 ≤ i ≤ n) chứa n số tự nhiên c[i][j] (1 ≤ j ≤ n) mô tả ma trận trọng số của G. Trong đó, với hai đỉnh i, j (i khác j) có cạnh nối thì 0 < c[i][j] ≤ 50, nếu không có cạnh nối thì c[i][j] = 10000 và c[i][i] = 0.

**Code:**
```cpp
#include <bits/stdc++.h>
using namespace std;

#define tests()     int test_cases; cin >> test_cases; while (test_cases--)
#define fastio()    ios::sync_with_stdio(false); cin.tie(nullptr);
#define endl        '\n'

int m;
short n, matrixAdj[101][101];

void solve1() {
    for (short u = 1; u <= n; ++u) {
        short in_deg = 0, out_deg = 0;
        for (short v = 1; v <= n; ++v) {
            in_deg += !!matrixAdj[v][u];
            out_deg += !!matrixAdj[u][v];
        }
        cout << in_deg << ' ' << out_deg << endl;
    }
}

void solve2() {
    cout << n << endl;
    for (short u = 1; u <= n; ++u) {
        for (short v = 1; v <= n; ++v) {
            if (u == v) cout << 0 << ' ';
            else if (matrixAdj[u][v]) cout << matrixAdj[u][v] << ' ';
            else cout << 10000 << ' ';
        }
        cout << endl;
    }
}

int main() {
    fastio();
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    short t;
    cin >> t;

    cin >> n >> m;
    for (int i = 1; i <= m; ++i) {
        int u, v, c;
        cin >> u >> v >> c;
        matrixAdj[u][v] = c;
    }

    (t == 1 ? solve1 : solve2)();
    return 0;
}
```