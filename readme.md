// ========================================================
// BAI 1 - TRR1001
// DO THI VO HUONG
// INPUT: MA TRAN KE
// t = 1: TINH BAC CAC DINH
// t = 2: XUAT DANH SACH CANH
// ========================================================

#include <bits/stdc++.h>
using namespace std;

int t, n;
int a[105][105]; // Ma tran ke

int main() {
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    // Nhap loai yeu cau va so dinh
    cin >> t >> n;

    // Nhap ma tran ke gom n hang, n cot
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> a[i][j];
        }
    }

    // YEU CAU 1: TINH BAC CAC DINH
    if (t == 1) {

        for (int i = 1; i <= n; i++) {

            // Khoi tao lai bac khi xet dinh moi
            int bac = 0;

            // Bac cua dinh i = so phan tu 1 tren hang i
            for (int j = 1; j <= n; j++) {
                if (a[i][j] == 1) {
                    bac++;
                }
            }

            cout << bac << " ";
        }
    }

    // YEU CAU 2: XUAT DANH SACH CANH
    else if (t == 2) {

        int m = 0;

        // Buoc 1: Dem so canh
        // Chi duyet nua tren ma tran de tranh dem trung
        for (int i = 1; i <= n; i++) {
            for (int j = i + 1; j <= n; j++) {
                if (a[i][j] == 1) {
                    m++;
                }
            }
        }

        // In so dinh va so canh
        cout << n << " " << m << endl;

        // Buoc 2: In danh sach canh
        // Duyet i, j tang dan nen dung thu tu tu dien
        for (int i = 1; i <= n; i++) {
            for (int j = i + 1; j <= n; j++) {
                if (a[i][j] == 1) {
                    cout << i << " " << j << endl;
                }
            }
        }
    }

    return 0;
}

/*
========================================================
                 KIEN THUC CAN NHO
========================================================

1. MA TRAN KE

   a[i][j] = 1: Co canh noi i va j.
   a[i][j] = 0: Khong co canh.

   Do thi vo huong:
       a[i][j] = a[j][i].

2. TINH BAC

   Bac dinh i = tong hang i.

       int bac = 0;
       for (int j = 1; j <= n; j++)
           bac += a[i][j];

   Tong bac tat ca cac dinh = 2*m.

3. DANH SACH CANH VO HUONG

   Chi duyet:
       for (int j = i+1; j <= n; j++)

   Vi canh (1,2) va (2,1) la cung mot canh.

4. NEU DO THI CO HUONG - TRR1012

   Tinh ban bac vao va ra:
       vao += a[j][i];
       ra  += a[i][j];

   Khi liet ke cung:
       for (int j = 1; j <= n; j++)

   Khong chia so cung cho 2.

5. NEU DO THI CO TRONG SO - TRR1010, TRR1021

   Theo quy uoc de bai:
       a[i][i] = 0;
       a[i][j] = 10000: Khong co canh.

   Kiem tra canh:
       if (i != j && a[i][j] != 10000)

   Tinh bac bang cach dem canh,
   KHONG cong cac trong so.

   In canh co trong so:
       cout << i << " " << j << " "
            << a[i][j] << endl;

6. DO PHUC TAP: O(n^2).

========================================================
*/



// ========================================================
// BAI 2 - TRR1002
// DO THI VO HUONG
// INPUT: MA TRAN KE
// t = 1: TINH BAC CAC DINH
// t = 2: XUAT DANH SACH KE
// ========================================================

#include <bits/stdc++.h>
using namespace std;

int t, n, a[105][105];

int main() {
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    cin >> t >> n;

    // Nhap ma tran ke
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> a[i][j];
        }
    }

    // YEU CAU 1: TINH BAC
    if (t == 1) {

        for (int i = 1; i <= n; i++) {

            int bac = 0;

            for (int j = 1; j <= n; j++) {
                if (a[i][j] == 1) {
                    bac++;
                }
            }

            cout << bac << " ";
        }
    }

    // YEU CAU 2: XUAT DANH SACH KE
    else if (t == 2) {

        // Danh sach ke chi in n, khong in m
        cout << n << endl;

        // Moi dinh i tuong ung voi mot dong
        for (int i = 1; i <= n; i++) {

            int dem = 0;

            // Buoc 1: Dem so dinh ke voi i
            for (int j = 1; j <= n; j++) {
                if (a[i][j] == 1) {
                    dem++;
                }
            }

            // In so luong dinh ke
            cout << dem << " ";

            // Buoc 2: In so hieu cac dinh ke
            for (int j = 1; j <= n; j++) {
                if (a[i][j] == 1) {
                    cout << j << " ";
                }
            }

            // Het danh sach ke cua i thi xuong dong
            cout << endl;
        }
    }

    return 0;
}

/*
========================================================
                  KIEN THUC CAN NHO
========================================================

1. DANH SACH KE

   Moi dong cua dinh i co dang:

       k v1 v2 ... vk

   k: So luong dinh ke.
   v1...vk: So hieu cac dinh ke.

   Vi du hang 0 1 0 1:
       In: 2 2 4

2. PHAN BIET DANH SACH CANH VA DANH SACH KE

   Danh sach canh:
       Moi dong la mot canh (u,v).
       In n m truoc.
       Vo huong chi duyet j = i+1.

   Danh sach ke:
       Moi dong la cac dinh ke cua mot dinh.
       Chi in n truoc.
       Luon duyet j = 1 den n.

3. NEU DINH CO LAP

   Dinh khong co dinh ke thi in 0.

4. NEU DO THI CO HUONG - TRR1013

   Phan t=2 giu nguyen.
   Phan t=1 thay bang:

       int vao = 0, ra = 0;

       for (int j = 1; j <= n; j++) {
           vao += a[j][i];
           ra += a[i][j];
       }

       cout << vao << " " << ra << endl;

5. NEU NHAP DANH SACH CANH

   Chuyen ve ma tran ke nhu TRR1004,
   sau do in danh sach ke nhu bai nay.

6. NEU NHAP DANH SACH KE

   Ap dung cho TRR1007, TRR1018:

       for (int i = 1; i <= n; i++) {
           int k;
           cin >> k;

           for (int j = 1; j <= k; j++) {
               int v;
               cin >> v;
               a[i][v] = 1;
           }
       }

7. DO PHUC TAP: O(n^2).

========================================================
*/



// ========================================================
// BAI 3 - TRR1004
// DO THI VO HUONG
// INPUT: DANH SACH CANH (n, m, m CAP u v)
// t = 1: TINH BAC CAC DINH
// t = 2: XUAT MA TRAN KE
// ========================================================

#include <bits/stdc++.h>
using namespace std;

int t, n, m;
int a[105][105]; // Mang toan cuc mac dinh bang 0

int main() {
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    // n: So dinh, m: So canh
    cin >> t >> n >> m;

    // Nhap m canh, KHONG PHAI n canh
    for (int i = 1; i <= m; i++) {
        int u, v;
        cin >> u >> v;

        // Do thi vo huong nen gan ca hai chieu
        a[u][v] = 1;
        a[v][u] = 1;
    }

    // Sau khi nhap, ta da co ma tran ke

    // YEU CAU 1: TINH BAC
    if (t == 1) {

        for (int i = 1; i <= n; i++) {

            int bac = 0;

            for (int j = 1; j <= n; j++) {
                if (a[i][j] == 1) {
                    bac++;
                }
            }

            cout << bac << " ";
        }
    }

    // YEU CAU 2: IN MA TRAN KE
    else if (t == 2) {

        // In so dinh truoc
        cout << n << endl;

        // In n hang, moi hang n phan tu
        for (int i = 1; i <= n; i++) {

            for (int j = 1; j <= n; j++) {
                cout << a[i][j] << " ";
            }

            cout << endl;
        }
    }

    return 0;
}

/*
========================================================
                  KIEN THUC CAN NHO
========================================================

1. PHAN BIET n VA m

   n: So dinh.
   m: So canh.

   Nhap danh sach canh phai duyet m lan.

2. CHUYEN DANH SACH CANH THANH MA TRAN KE

       cin >> u >> v;

       a[u][v] = 1;
       a[v][u] = 1;

   Vi du canh (2,4):
       a[2][4] = 1;
       a[4][2] = 1;

3. NEU DO THI CO HUONG - TRR1015

   Chi gan:
       a[u][v] = 1;

   Khong gan nguoc lai a[v][u].

4. TINH BAC TRUC TIEP KHI NHAP CANH

   Co the dung mang bac:

       int bac[105] = {};

   Khi nhap canh u,v:
       bac[u]++;
       bac[v]++;

   Moi canh lam tang bac cua hai dau mut len 1.

5. TINH BAC VAO, RA KHI NHAP CUNG

   Voi cung u -> v:
       ra[u]++;
       vao[v]++;

6. NEU DOI SANG DANH SACH KE

   Buoc 1: Nhap canh thanh ma tran ke.
   Buoc 2: Xuat danh sach ke nhu TRR1002.

7. NEU DOI SANG MA TRAN LIEN THUOC

   Buoc 1: Nhap canh thanh ma tran ke.
   Buoc 2: Dung cach lam cua TRR1003.

8. NEU DANH SACH CANH CO TRONG SO

   Ap dung TRR1011, TRR1022.

   Khoi tao ma tran trong so:

       for (int i = 1; i <= n; i++) {
           for (int j = 1; j <= n; j++) {
               if (i == j)
                   a[i][j] = 0;
               else
                   a[i][j] = 10000;
           }
       }

   Nhap u, v, w:

       cin >> u >> v >> w;
       a[u][v] = w;

   Neu vo huong:
       a[v][u] = w;

9. DO PHUC TAP: O(m + n^2).

========================================================
*/



// ========================================================
// BAI 4 - TRR1007
// DO THI VO HUONG
// INPUT: DANH SACH KE (n DONG, MOI DONG k v1 v2 ... vk)
// t = 1: TINH BAC CAC DINH
// t = 2: XUAT MA TRAN KE
// ========================================================

#include <bits/stdc++.h>
using namespace std;

int t, n, a[105][105];

int main() {
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    cin >> t >> n;

    // NHAP DANH SACH KE

    // Moi dong i ung voi danh sach ke cua dinh i
    for (int i = 1; i <= n; i++) {

        int k;

        // Nhap so luong dinh ke cua i
        cin >> k;

        // Nhap k dinh ke
        for (int j = 1; j <= k; j++) {
            int v;

            // v la so hieu cua dinh ke
            cin >> v;

            a[i][v] = 1;
        }
    }

    // Sau khi nhap, ta da co ma tran ke

    // YEU CAU 1: TINH BAC
    if (t == 1) {

        for (int i = 1; i <= n; i++) {

            int bac = 0;

            for (int j = 1; j <= n; j++) {
                if (a[i][j] == 1) {
                    bac++;
                }
            }

            cout << bac << " ";
        }
    }

    // YEU CAU 2: IN MA TRAN KE
    else if (t == 2) {

        cout << n << endl;

        for (int i = 1; i <= n; i++) {

            for (int j = 1; j <= n; j++) {
                cout << a[i][j] << " ";
            }

            cout << endl;
        }
    }

    return 0;
}

/*
========================================================
                  KIEN THUC CAN NHO
========================================================

1. DINH DANG DANH SACH KE

       k v1 v2 ... vk

   Vi du dinh 1 co dong:
       2 2 4

   Nghia la:
       k = 2
       Dinh 1 ke voi dinh 2 va dinh 4.

   Can gan:
       a[1][2] = 1;
       a[1][4] = 1;

2. CHU Y CAC BIEN

   i: Dinh dang xet.
   k: So luong dinh ke.
   j: Bien dem so lan nhap.
   v: So hieu dinh ke.

   Gan a[i][v] = 1.
   KHONG gan a[i][j] = 1.

3. KHONG CAN GAN a[v][i] = 1

   Vi de cung cap danh sach ke cua tat ca cac dinh.
   Khi doc den dinh v, canh nguoc se duoc nhap.

4. TINH BAC TRUC TIEP

   Doi voi do thi vo huong:
       Bac cua dinh i chinh la k.

   Co the luu bac[i] = k ngay khi nhap.

5. NEU DO THI CO HUONG - TRR1018

   Cach nhap va in ma tran giu nguyen.

   Chi thay phan tinh bac thanh:
       vao += a[j][i];
       ra  += a[i][j];

6. NEU XUAT DANH SACH CANH

   Sau khi nhap thanh ma tran ke,
   dung cach lam TRR1001 hoac TRR1012.

   Vo huong: j = i+1.
   Co huong: j = 1.

7. AP DUNG CHO EULER TRONG DE THI THU

   Neu de Euler nhap danh sach ke,
   dung cung cach nhap trong bai nay.
   Sau do chay thuat toan Euler tren ma tran a.

8. LUU Y LOI TRONG DE TRR1007

   Vi du 1 trong tai lieu bi chep nham danh sach canh.

   Code nay lam dung mo ta de:
   Ca t=1 va t=2 deu nhap danh sach ke.

9. DO PHUC TAP: O(n^2).

========================================================
*/



// ========================================================
// BAI 5 - TRR1012
// DO THI CO HUONG
// INPUT: MA TRAN KE
// t = 1: TINH BAN BAC VAO VA BAN BAC RA
// t = 2: XUAT DANH SACH CUNG
// ========================================================

#include <bits/stdc++.h>
using namespace std;

int t, n, a[105][105];

int main() {
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    cin >> t >> n;

    // Nhap ma tran ke cua do thi co huong
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> a[i][j];
        }
    }

    // YEU CAU 1: TINH BAN BAC VAO VA RA
    if (t == 1) {

        for (int i = 1; i <= n; i++) {

            int vao = 0, ra = 0;

            for (int j = 1; j <= n; j++) {

                // a[i][j] = 1: Cung di tu i den j
                // Tang ban bac ra cua i
                if (a[i][j] == 1) {
                    ra++;
                }

                // a[j][i] = 1: Cung di tu j den i
                // Tang ban bac vao cua i
                if (a[j][i] == 1) {
                    vao++;
                }
            }

            // De yeu cau in bac VAO truoc, RA sau
            // Moi dinh in mot dong
            cout << vao << " " << ra << endl;
        }
    }

    // YEU CAU 2: XUAT DANH SACH CUNG
    else if (t == 2) {

        int m = 0;

        // Do thi co huong nen phai duyet toan bo ma tran
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= n; j++) {
                if (a[i][j] == 1) {
                    m++;
                }
            }
        }

        cout << n << " " << m << endl;

        // In danh sach cung theo thu tu tu dien
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= n; j++) {
                if (a[i][j] == 1) {
                    cout << i << " " << j << endl;
                }
            }
        }
    }

    return 0;
}

/*
========================================================
                  KIEN THUC CAN NHO
========================================================

1. TINH BAN BAC

   Ban bac ra = tong HANG.
   Ban bac vao = tong COT.

       ra  += a[i][j];
       vao += a[j][i];

   Tong ban bac vao = tong ban bac ra = m.

2. PHAN BIET CO HUONG VA VO HUONG

   Vo huong:
       Liet ke canh voi j = i+1.

   Co huong:
       Liet ke cung voi j = 1.

   Cung (1,2) va cung (2,1) la hai cung khac nhau.

3. NHAP DANH SACH CUNG

       cin >> u >> v;
       a[u][v] = 1;

   Khong gan ca hai chieu nhu do thi vo huong.

4. CAC BAI BIEN THE

   TRR1013:
       Giu nguyen cach tinh bac.
       Xuat danh sach ke nhu TRR1002.

   TRR1014:
       Xuat ma tran lien thuoc co huong.

   TRR1015:
       Nhap danh sach cung, in ma tran ke.

   TRR1016:
       Nhap danh sach cung, in danh sach ke.

   TRR1018:
       Nhap danh sach ke, in ma tran ke.

   TRR1019:
       Nhap danh sach ke, in danh sach cung.

5. AP DUNG CHO KIEM TRA EULER CO HUONG

   Euler:
       Lien thong manh.
       Moi dinh co vao = ra.

   Nua Euler nhung khong Euler:
       Lien thong yeu.
       Mot dinh co ra - vao = 1.
       Mot dinh co ra - vao = -1.
       Cac dinh con lai vao = ra.

6. DO THI CO TRONG SO

   Tinh bac bang cach dem so canh ton tai,
   khong phai tong trong so.

7. DO PHUC TAP: O(n^2).

========================================================
*/



// ========================================================
// BAI 6 - TRR1003
// DO THI VO HUONG
// INPUT: MA TRAN KE
// t = 1: TINH BAC CAC DINH
// t = 2: XUAT MA TRAN LIEN THUOC (n HANG, m COT)
// ========================================================

#include <bits/stdc++.h>
using namespace std;

int t, n;
int a[105][105];

// Luu hai dau mut cua cac canh
// Toi da 100*99/2 = 4950 canh vo huong
int dau[5005], cuoi[5005];

int main() {
    freopen("DT.INP", "r", stdin);
    freopen("DT.OUT", "w", stdout);

    cin >> t >> n;

    // Nhap ma tran ke
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> a[i][j];
        }
    }

    // YEU CAU 1: TINH BAC
    if (t == 1) {

        for (int i = 1; i <= n; i++) {

            int bac = 0;

            for (int j = 1; j <= n; j++) {
                if (a[i][j] == 1) {
                    bac++;
                }
            }

            cout << bac << " ";
        }
    }

    // YEU CAU 2: TAO MA TRAN LIEN THUOC
    else if (t == 2) {

        int m = 0;

        // Buoc 1: Liet ke va luu cac canh
        // Duyet nua tren de tranh trung canh vo huong
        for (int i = 1; i <= n; i++) {
            for (int j = i + 1; j <= n; j++) {

                if (a[i][j] == 1) {

                    m++;

                    // Luu hai dau mut cua canh thu m
                    dau[m] = i;
                    cuoi[m] = j;
                }
            }
        }

        // Buoc 2: In kich thuoc ma tran lien thuoc
        // n hang va m cot
        cout << n << " " << m << endl;

        // Buoc 3: In ma tran lien thuoc
        for (int i = 1; i <= n; i++) {

            // k la chi so cua canh, khong phai dinh
            for (int k = 1; k <= m; k++) {

                // Neu i la dau mut cua canh k
                // Thi dien so 1
                if (i == dau[k] || i == cuoi[k]) {
                    cout << 1 << " ";
                }

                // Neu dinh i khong thuoc canh k
                // Thi dien so 0
                else {
                    cout << 0 << " ";
                }
            }

            cout << endl;
        }
    }

    return 0;
}

/*
========================================================
                  KIEN THUC CAN NHO
========================================================

1. MA TRAN LIEN THUOC

   So hang = n.
   So cot = m.

   Moi cot k tuong ung voi mot canh.

2. LUU DANH SACH CANH

       m++;
       dau[m] = i;
       cuoi[m] = j;

   Vi du:
       Canh 1 = (1,2)
       Canh 2 = (1,4)
       Canh 3 = (2,3)

3. MA TRAN LIEN THUOC VO HUONG

   Moi cot co hai so 1,
   tai hai dau mut cua canh.

       if (i == dau[k] || i == cuoi[k])
           cout << 1 << " ";
       else
           cout << 0 << " ";

4. MA TRAN LIEN THUOC CO HUONG

   Theo quy uoc trong de PTIT:
       Dinh dau: +1.
       Dinh cuoi: -1.

   Sua phan in thanh:

       if (i == dau[k])
           cout << 1 << " ";
       else if (i == cuoi[k])
           cout << -1 << " ";
       else
           cout << 0 << " ";

   Khi luu cung phai duyet toan bo ma tran:

       for (int j = 1; j <= n; j++)

   Do thi co huong co the co toi 9900 cung,
   nen tang kich thuoc dau[], cuoi[] len 10005.

   Ap dung: TRR1014.

5. NEU NHAP DANH SACH CANH - TRR1006, TRR1017

   Chuyen sang ma tran ke nhu TRR1004/1015.
   Sau do xuat ma tran lien thuoc nhu bai nay.

6. NEU NHAP DANH SACH KE

   Chuyen sang ma tran ke nhu TRR1007.
   Sau do xuat ma tran lien thuoc.

7. CAC LOI CAN TRANH

   - Nham n cot voi m cot.
   - Khai bao mang canh chi co 100 phan tu.
   - Dem trung canh vo huong.
   - Sai dau +1 va -1 trong do thi co huong.

8. DO PHUC TAP: O(n^2 + n*m).

========================================================
*/



// ========================================================
// BAI 7 - TRR2012
// DO THI VO HUONG
// INPUT: MA TRAN KE
// YEU CAU: TIM CAC THANH PHAN LIEN THONG BANG BFS
// OUTPUT: SO THANH PHAN VA CAC DINH THUOC TUNG THANH PHAN
// KHONG CO BIEN t
// ========================================================

#include <bits/stdc++.h>
using namespace std;

int n;
int a[105][105];

// nhom[u] = 0: Dinh u chua duoc tham
// nhom[u] = k: Dinh u thuoc thanh phan lien thong thu k
int nhom[105];

// s: Dinh bat dau BFS
// dem: So hieu thanh phan lien thong
void BFS(int s, int dem) {

    queue<int> q;

    // Dua dinh bat dau vao queue
    q.push(s);

    // Danh dau s thuoc thanh phan thu dem
    nhom[s] = dem;

    while (!q.empty()) {

        // Lay dinh dau hang doi
        int u = q.front();
        q.pop();

        // Duyet cac dinh ke cua u
        for (int v = 1; v <= n; v++) {

            // Neu v ke voi u va chua duoc tham
            if (a[u][v] == 1 && nhom[v] == 0) {

                // Gan v vao cung thanh phan lien thong
                nhom[v] = dem;

                // Dua v vao queue de duyet tiep
                q.push(v);
            }
        }
    }
}

int main() {
    freopen("TK.INP", "r", stdin);
    freopen("TK.OUT", "w", stdout);

    // Bai nay khong co bien t
    cin >> n;

    // Nhap ma tran ke
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> a[i][j];
        }
    }

    int dem = 0; // So thanh phan lien thong

    // Duyet tat ca cac dinh
    for (int i = 1; i <= n; i++) {

        // Neu dinh i chua thuoc thanh phan nao
        if (nhom[i] == 0) {

            // Tim thay mot thanh phan lien thong moi
            dem++;

            // BFS de gan nhom cho tat ca cac dinh
            // co the di toi tu i
            BFS(i, dem);
        }
    }

    // In so thanh phan lien thong
    cout << dem << endl;

    // In cac dinh thuoc tung thanh phan
    for (int k = 1; k <= dem; k++) {

        // Duyet i tang dan de in dung thu tu tang
        for (int i = 1; i <= n; i++) {

            if (nhom[i] == k) {
                cout << i << " ";
            }
        }

        cout << endl;
    }

    return 0;
}

/*
========================================================
                  KIEN THUC CAN NHO
========================================================

1. THANH PHAN LIEN THONG

   La mot nhom dinh co the di toi nhau trong
   do thi vo huong.

   Vi du:
       1 -- 2 -- 3       4 -- 5

   Co 2 thanh phan lien thong:
       {1,2,3}
       {4,5}

2. DEM SO THANH PHAN LIEN THONG

   Moi lan bat dau DFS/BFS tu dinh chua tham
   thi dem tang len 1.

       for (int i = 1; i <= n; i++) {
           if (!visited[i]) {
               dem++;
               DFS(i);
           }
       }

   Neu dem == 1 thi do thi lien thong.

3. NEU DE YEU CAU DFS THAY VI BFS

   Thay ham BFS bang:

       void DFS(int u, int dem) {
           nhom[u] = dem;

           for (int v = 1; v <= n; v++) {
               if (a[u][v] && nhom[v] == 0) {
                   DFS(v, dem);
               }
           }
       }

   Sau do thay BFS(i, dem) bang DFS(i, dem).

4. TAI SAO KHONG IN TRUC TIEP TRONG BFS?

   Vi de yeu cau cac dinh trong moi thanh phan
   phai theo thu tu tang dan.

   Thu tu BFS khong nhat thiet tang dan.

   Dung nhom[i] de luu thanh phan,
   sau do duyet i tang dan khi in.

5. KIEM TRA LIEN THONG YEU

   Ap dung cho do thi co huong.

   Bo huong cua cac cung bang cach thay:

       a[u][v]

   Thanh:

       a[u][v] || a[v][u]

6. KIEM TRA LIEN THONG MANH

   Ap dung TRR2015, TRR2018.

   Voi moi dinh s:
       Reset visited.
       DFS/BFS(s).
       Kiem tra co tham du n dinh khong.

   Neu tat ca cac lan deu tham du n dinh
   thi do thi lien thong manh.

   Neu khong manh, kiem tra lien thong yeu.

   Quy uoc output:
       1: Lien thong manh.
       2: Chi lien thong yeu.
       0: Khong lien thong yeu.

7. TIM DUONG DI DFS/BFS

   Khi tham dinh moi v tu u, luu:

       parent[v] = u;

   Sau do truy vet tu dinh dich ve dinh dau.
   Dao nguoc de thu duong di can tim.

8. LOI QUAN TRONG CUA BFS

   Phai danh dau khi push vao queue,
   KHONG doi den khi pop ra moi danh dau.

9. DO PHUC TAP: O(n^2).

========================================================
*/



// ========================================================
// BAI 8 - TRR2021
// DO THI VO HUONG
// INPUT: MA TRAN KE
// YEU CAU: TIM DINH TRU BANG DFS
// OUTPUT: SO DINH TRU VA DANH SACH DINH TRU
// KHONG CO BIEN t
// ========================================================

#include <bits/stdc++.h>
using namespace std;

int n;
int a[105][105];
bool visited[105];

// HAM DFS CO BAN
void DFS(int u) {

    // Danh dau dinh u da duoc tham
    visited[u] = true;

    // Duyet cac dinh ke cua u
    for (int v = 1; v <= n; v++) {

        if (a[u][v] == 1 && !visited[v]) {
            DFS(v);
        }
    }
}

// HAM DEM THANH PHAN LIEN THONG
// x = 0: Khong loai dinh nao
// x > 0: Loai dinh x khoi qua trinh duyet
int demTPLT(int x) {

    // Reset trang thai tham truoc moi lan dem
    memset(visited, false, sizeof(visited));

    // Gia lap viec xoa dinh x:
    // Danh dau x da tham, DFS se khong di qua x
    if (x != 0) {
        visited[x] = true;
    }

    int dem = 0;

    // Dem so thanh phan lien thong
    for (int i = 1; i <= n; i++) {

        // Moi lan DFS moi la mot thanh phan lien thong
        if (!visited[i]) {
            dem++;
            DFS(i);
        }
    }

    return dem;
}

int main() {
    freopen("TK.INP", "r", stdin);
    freopen("TK.OUT", "w", stdout);

    cin >> n;

    // Nhap ma tran ke
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> a[i][j];
        }
    }

    // Buoc 1: Dem TPLT cua do thi ban dau
    // Truyen 0 nghia la khong loai dinh nao
    int banDau = demTPLT(0);

    int tru[105]; // Mang luu cac dinh tru
    int dem = 0;  // So dinh tru

    // Buoc 2: Thu loai lan luot tung dinh
    for (int i = 1; i <= n; i++) {

        // Dem lai TPLT sau khi loai dinh i
        int sauKhiXoa = demTPLT(i);

        // Neu so TPLT tang thi i la dinh tru
        if (sauKhiXoa > banDau) {

            dem++;
            tru[dem] = i;
        }
    }

    // Buoc 3: In so luong dinh tru
    cout << dem << endl;

    // Neu co dinh tru thi in danh sach
    if (dem > 0) {

        for (int i = 1; i <= dem; i++) {
            cout << tru[i] << " ";
        }

        cout << endl;
    }

    return 0;
}

/*
========================================================
                  KIEN THUC CAN NHO
========================================================

1. DINH TRU

   Dinh tru la dinh ma khi xoa no,
   so thanh phan lien thong tang len.

   Vi du:
       1 -- 2 -- 3

   Dinh 2 la dinh tru.

2. CACH TIM DINH TRU

   Buoc 1:
       int banDau = demTPLT(0);

   Buoc 2:
       Thu loai tung dinh i.
       int sauKhiXoa = demTPLT(i);

   Buoc 3:
       Neu sauKhiXoa > banDau
       thi i la dinh tru.

3. TAI SAO DANH DAU visited[x] = true?

   Thay vi xoa dinh x khoi ma tran,
   ta gia lap rang x da duoc tham.

   DFS chi di qua cac dinh chua duoc tham,
   nen no se khong di qua x nua.

4. TAI SAO SO SANH VOI banDau?

   Vi do thi goc co the co nhieu TPLT.

   Phai so sanh so TPLT truoc va sau khi xoa.

   KHONG luon dung:
       sauKhiXoa > 1

5. NEU DE YEU CAU BFS - TRR2024

   Thay ham DFS thanh:

       void BFS(int s) {
           queue<int> q;
           q.push(s);
           visited[s] = true;

           while (!q.empty()) {
               int u = q.front();
               q.pop();

               for (int v = 1; v <= n; v++) {
                   if (a[u][v] && !visited[v]) {
                       visited[v] = true;
                       q.push(v);
                   }
               }
           }
       }

   Trong ham demTPLT, thay:
       DFS(i);
   Bang:
       BFS(i);

   Phan con lai giu nguyen.

6. NEU DE HOI CANH CAU

   Thay vi danh dau dinh,
   xoa canh:

       a[i][j] = a[j][i] = 0;

   Dem lai TPLT.

   Sau do khoi phuc canh:
       a[i][j] = a[j][i] = 1;

7. LOI CAN TRANH

   - Quen reset visited.
   - Danh dau dinh x truoc khi reset visited.
   - Nham dinh tru voi dinh bac cao.
   - Quen dem TPLT ban dau.

8. DO PHUC TAP: O(n^3).

   n <= 100 nen khong can hoc Tarjan
   cho dang bai nay.

========================================================
*/



// ========================================================
// BAI 9 - TRR2027
// DO THI VO HUONG
// INPUT: MA TRAN KE
// YEU CAU: TIM CANH CAU BANG DFS
// OUTPUT: SO CANH CAU VA DANH SACH CANH CAU
// KHONG CO BIEN t
// ========================================================

#include <bits/stdc++.h>
using namespace std;

int n;
int a[105][105];
bool visited[105];

// HAM DFS CO BAN
void DFS(int u) {

    visited[u] = true;

    for (int v = 1; v <= n; v++) {

        if (a[u][v] == 1 && !visited[v]) {
            DFS(v);
        }
    }
}

// HAM DEM THANH PHAN LIEN THONG
int demTPLT() {

    // Reset visited truoc moi lan dem
    memset(visited, false, sizeof(visited));

    int dem = 0;

    for (int i = 1; i <= n; i++) {

        if (!visited[i]) {
            dem++;
            DFS(i);
        }
    }

    return dem;
}

int main() {
    freopen("TK.INP", "r", stdin);
    freopen("TK.OUT", "w", stdout);

    cin >> n;

    // Nhap ma tran ke
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> a[i][j];
        }
    }

    // Buoc 1: Dem TPLT ban dau
    int banDau = demTPLT();

    // Mang luu hai dau mut cua cac canh cau
    int dau[5005], cuoi[5005];

    int dem = 0; // So canh cau

    // Buoc 2: Thu tung canh cua do thi
    // Vo huong nen chi duyet j > i
    for (int i = 1; i <= n; i++) {
        for (int j = i + 1; j <= n; j++) {

            // Chi xu ly neu canh ton tai
            if (a[i][j] == 1) {

                // Tam thoi xoa canh (i,j)
                // Vo huong nen xoa ca hai chieu
                a[i][j] = 0;
                a[j][i] = 0;

                // Dem TPLT sau khi xoa canh
                int sauKhiXoa = demTPLT();

                // Neu so TPLT tang thi la canh cau
                if (sauKhiXoa > banDau) {

                    dem++;

                    dau[dem] = i;
                    cuoi[dem] = j;
                }

                // BAT BUOC khoi phuc canh
                // De thu canh tiep theo
                a[i][j] = 1;
                a[j][i] = 1;
            }
        }
    }

    // Buoc 3: In so luong canh cau
    cout << dem << endl;

    // In danh sach canh cau
    for (int i = 1; i <= dem; i++) {
        cout << dau[i] << " " << cuoi[i] << endl;
    }

    return 0;
}

/*
========================================================
                  KIEN THUC CAN NHO
========================================================

1. CANH CAU

   Canh cau la canh ma khi xoa no,
   so thanh phan lien thong tang len.

2. CACH TIM CANH CAU

   Buoc 1: Dem TPLT ban dau.

   Buoc 2: Xoa canh:
       a[i][j] = 0;
       a[j][i] = 0;

   Buoc 3: Dem lai TPLT.

   Buoc 4:
       Neu TPLT tang thi la canh cau.

   Buoc 5: Khoi phuc canh:
       a[i][j] = 1;
       a[j][i] = 1;

3. PHAN BIET DINH TRU VA CANH CAU

   Dinh tru:
       Loai dinh bang visited[x] = true.

   Canh cau:
       Loai canh bang cach gan ma tran = 0.

   Ca hai deu so sanh TPLT truoc va sau.

4. NEU DO THI LA CAY

   Moi canh cua cay deu la canh cau.

5. NEU CANH NAM TREN MOT CHU TRINH

   Canh do khong phai canh cau
   trong do thi vo huong.

6. DO THI DINH CHIEU DUOC

   Do thi vo huong dinh chieu manh duoc khi:
       - Lien thong.
       - Khong co canh cau.

7. NEU DE YEU CAU BFS - TRR2030

   Lay ham BFS trong comment TRR2021.

   Thay loi goi DFS(i) trong demTPLT()
   bang BFS(i).

   Phan xoa va khoi phuc canh giu nguyen.

8. CAC LOI QUAN TRONG

   - Quen xoa ca hai chieu.
   - Quen khoi phuc canh.
   - Quen reset visited.
   - Duyet ca hai nua ma tran.
   - Dem canh cau trung lap.

9. DO PHUC TAP: O(m*n^2).

   Voi n <= 100, co the dung cach xoa thu,
   khong can hoc thuat toan Tarjan.

========================================================
*/



// ========================================================
// BAI 10 - TRR4001
// DO THI VO HUONG
// INPUT: MA TRAN KE VA DINH XUAT PHAT s
// t = 1: TIM CAY KHUNG BANG DFS
// t = 2: TIM CAY KHUNG BANG BFS
// OUTPUT: SO CANH CAY KHUNG VA DANH SACH CANH
// ========================================================

#include <bits/stdc++.h>
using namespace std;

int t, n, s;
int a[105][105];

bool visited[105];

// Mang luu cac canh cua cay khung
int dau[105], cuoi[105];

int dem = 0; // So canh da luu

// HAM TIM CAY KHUNG BANG DFS
void DFS(int u) {

    visited[u] = true;

    // Duyet cac dinh ke cua u
    for (int v = 1; v <= n; v++) {

        // Neu v la dinh ke chua duoc tham
        if (a[u][v] == 1 && !visited[v]) {

            // Luu canh (u,v) vao cay khung
            dem++;

            dau[dem] = u;
            cuoi[dem] = v;

            // Tiep tuc DFS tu dinh v
            DFS(v);
        }
    }
}

// HAM TIM CAY KHUNG BANG BFS
void BFS(int s) {

    queue<int> q;

    // Dua dinh xuat phat vao queue
    q.push(s);
    visited[s] = true;

    while (!q.empty()) {

        int u = q.front();
        q.pop();

        // Duyet cac dinh ke cua u
        for (int v = 1; v <= n; v++) {

            if (a[u][v] == 1 && !visited[v]) {

                // Danh dau ngay khi phat hien dinh moi
                visited[v] = true;

                // Luu canh (u,v) vao cay khung
                dem++;

                dau[dem] = u;
                cuoi[dem] = v;

                // Dua dinh v vao queue
                q.push(v);
            }
        }
    }
}

int main() {
    freopen("CK.INP", "r", stdin);
    freopen("CK.OUT", "w", stdout);

    // t: Loai thuat toan
    // n: So dinh
    // s: Dinh xuat phat
    cin >> t >> n >> s;

    // Nhap ma tran ke
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cin >> a[i][j];
        }
    }

    // t = 1: Tim cay khung bang DFS
    if (t == 1) {
        DFS(s);
    }

    // t = 2: Tim cay khung bang BFS
    else if (t == 2) {
        BFS(s);
    }

    // Cay khung cua do thi n dinh phai co n-1 canh
    // Neu khong du n-1 canh thi khong tim duoc cay khung
    if (dem != n - 1) {
        cout << 0;
    }

    else {

        // In so luong canh cua cay khung
        cout << dem << endl;

        // In cac canh THEO THU TU DUYET
        for (int i = 1; i <= dem; i++) {
            cout << dau[i] << " " << cuoi[i] << endl;
        }
    }

    return 0;
}

/*
========================================================
                  KIEN THUC CAN NHO
========================================================

1. TINH CHAT CUA CAY KHUNG

   Cay khung co:
       - Tat ca n dinh cua do thi.
       - Dung n-1 canh.
       - Lien thong.
       - Khong co chu trinh.

2. TIM CAY KHUNG DFS

   Su dung DFS thong thuong.

   Moi khi phat hien dinh v chua tham tu u,
   luu canh (u,v).

       dem++;
       dau[dem] = u;
       cuoi[dem] = v;

       DFS(v);

3. TIM CAY KHUNG BFS

   Su dung BFS thong thuong.

   Luu canh (u,v) ngay khi phat hien dinh moi
   va dua dinh vao queue.

4. VI DU

   Do thi co canh:
       (1,2), (1,3), (2,4), (3,4)

   Bat dau tu dinh 1.

   Cay khung DFS:
       1 2
       2 4
       4 3

   Cay khung BFS:
       1 2
       1 3
       2 4

   Ca hai deu co 3 canh.

5. NEU KHONG DU n-1 CANH

   Nghia la chua duyet du n dinh.

   Khong ton tai cay khung cua toan bo do thi.

   In 0.

   KHONG duyet tiep cac dinh chua tham
   vi khi do se tao rung cay, khong phai cay khung.

6. THU TU IN CANH

   Phai in theo thu tu thuc hien DFS/BFS.

   Khong dung sort.
   Khong tu y doi (u,v) thanh (v,u).

7. AP DUNG TIM DUONG DI

   Moi khi phat hien dinh v tu u,
   co the gan:

       parent[v] = u;

   Truy vet tu dich ve nguon bang parent[].

8. PHAN BIET CAY KHUNG THUONG VA NHO NHAT

   DFS/BFS:
       Tim mot cay khung thong thuong.
       Khong quan tam trong so.

   Prim - TRR4004:
       Chon canh nhe nhat noi cay dang xay dung
       voi mot dinh ben ngoai.

   Kruskal - TRR4007:
       Xet cac canh theo trong so tang dan.
       Chi them canh neu khong tao chu trinh.

   Prim va Kruskal tim cay khung nho nhat.

9. DO PHUC TAP: O(n^2).

10. TEN FILE: CK.INP VA CK.OUT.

========================================================
*/



// ========================================================
// TONG KET 1 - BA CACH NHAP DU LIEU DO THI
// ========================================================

// A. MA TRAN KE

for (int i = 1; i <= n; i++)
    for (int j = 1; j <= n; j++)
        cin >> a[i][j];


// B. DANH SACH CANH

for (int i = 1; i <= m; i++) {
    int u, v;
    cin >> u >> v;

    a[u][v] = 1;
    a[v][u] = 1; // Chi them neu vo huong
}


// C. DANH SACH KE

for (int i = 1; i <= n; i++) {
    int k;
    cin >> k;

    for (int j = 1; j <= k; j++) {
        int v;
        cin >> v;

        a[i][v] = 1;
    }
}



// ========================================================
// TONG KET 2 - DFS VA DEM THANH PHAN LIEN THONG
// AP DUNG CHO LIEN THONG, DINH TRU, CANH CAU
// ========================================================

void DFS(int u) {
    visited[u] = true;

    for (int v = 1; v <= n; v++) {
        if (a[u][v] && !visited[v])
            DFS(v);
    }
}

int demTPLT() {
    memset(visited, false, sizeof(visited));

    int dem = 0;

    for (int i = 1; i <= n; i++) {
        if (!visited[i]) {
            dem++;
            DFS(i);
        }
    }

    return dem;
}
