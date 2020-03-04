# 配列
## 配列とは
ベクトルや行列を格納するための変数として配列を使うと便利
例えば，あるベクトル
<br><br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/eq1.png" width="200px">
<br><br>
は配列を使って
```c++
double v[3];  //double型の変数が３つ用意される
v[0] = 1.0;   //3つの変数には通し番号が0からつけられ
v[1] = 2.5;   //0番目，1番目, 2番目の変数となる
v[2] = 3.2;   //それぞれv[0], v[1], v[2]と書くことができる
```
のように宣言して，各成分に値を代入する．<br>
同じことを変数の初期化機能を使って宣言時に値を代入することもできる
（宣言時にしかできない）
```c++
double v[3] = {1.0, 2.5, 3.2};
```
文字列も配列を使って格納する
```c++
char ss[4];
ss[0] = 'a';
ss[1] = 'b';
ss[2] = 'c';
ss[3] = '\0';
```
「\0」はどこまでが文字列かを判定するため最後にヌル文字「\0」が必要<br>
ただし，初期化する場合には省略する
```c++
char ss[4] = "abc";
```
## ソースファイル１
double型の配列と文字列を表示させるプログラム<br>
「array1.cpp」という名前で保存
```c++:array1.cpp
#include <iostream>
using namespace std;

int main(){
  int i;
  double v[3] = {1.0, 2.5, 3.2};
  char ss[4] = "abc";

  for( i=0; i<3; i++ ){
    cout << "v[" << i << "] = " << v[i] << endl;
  }
  cout << "ss = " << ss << endl;

  return 0;
}
```
実行すれば以下のようになる
```
v[0] = 1
v[1] = 2.5
v[2] = 3.2
ss = abc
```
## ソースファイル２
3次元ベクトルの大きさを求め，表示させるプログラム<br>
「array2.cpp」という名前で保存
```c++:array2.cpp
#include <iostream>
#include <math.h>
using namespace std;

int main(){
  int i;
  double sum = 0.0;
  double v[3] = {1.0, 2.5, 3.2};

  for( i=0; i<3; i++ ){
    sum += v[i]*v[i];
  }
  sum = sqrt(sum);

  for( i=0; i<3; i++ ){
    cout << "v[" << i << "] = " << v[i] << endl;
  }
  cout << "|v| = " << sum << endl;

  return 0;
}
```
配列でなくても
```c++
double sum = 0.0;
```
のように宣言時に初期化できる．<br>
<br>
sqrt関数は，平方根を計算するための組み込み関数<br>
この関数を使用するためにmath.hをインクルードする必要がある．<br>

## ソースファイル３
行列は多次元配列を使用して格納することができる．<br>
<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/eq2.png" width="200px">
<br>
は，
```c++
double A[3][3];
A[0][0] = 1.0;
A[0][1] = 0.2;
・
・
A[2][2] = 1.0;
```
または，
```c++
double A[3][3] = {1.0, 0.2, 0.5,
                  0.3, 2.0, 0.8,
                  0.4, 0.9, 1.0};
```
のように初期化できる．<br><br>
この行列をコマンドプロンプトに表示させるプログラムを作成する．
<br>
「array3.cpp」という名前で保存
```c++:array3.cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main(){
  int i,j;
  double A[3][3] = {1.0, 0.2, 0.5,
                    0.3, 2.0, 0.8,
                    0.4, 0.9, 1.0};

  cout << "[A] = " << endl;
  for( i=0; i<3; i++ ){
    for( j=0; j<3; j++ ){
      cout << setw(10) << fixed << setprecision(2) << A[i][j];
    }
    cout << endl;
  }

  return 0;
}
```
cout << の後にある<br>
setw(10) << fixed << setprecision(2)<br>
は，coutの書式指定である．
これらを使用するために<iomainp>をインクルードしている．
いずれも名前空間は「std」である．
## coutの書式指定
マニュピュレータで書式指定をする．以下にいくつか例を示す．<br>
123の出力
```c++
cout << 123
//123      必要な幅で出力
cout << setw(6) << 123
//␣␣␣123    スペースをいれて6文字で出力
cout << setw(6) << left << 123
//123␣␣␣    スペースを入れて6文字左寄せで出力
```
123.45の出力
```c++
cout << 123.45
//123.450000    標準の幅で出力
cout << setw(13) << 123.45
//␣␣␣123.450000  スペースを入れて13文字で出力，小数点以下は標準出力
cout << setw(9) << fixed << setprecision(2) << 123.45
//␣␣␣123.45      スペースを入れて9文字で出力，小数点以下は2桁
```
123.45の出力
```c++
cout << scientific << 123.45
//1.234500e+02    標準の幅で出力
cout << scientific << setw(13) << 123.45
//␣1.234500e+02   スペースを入れて13文字で出力，小数点以下は標準桁数
cout << scientific << setw(13) << setprecision(4) << 123.45
//␣␣␣1.2345e+02    スペースを入れて13文字で出力，小数点以下は4桁
```

"abcd"の出力
```c++
cout << setw(7) << "abcd"
//␣␣␣abcd   スペースを入れて7文字で出力
```
## ソースファイル４
２つの行列<br>
<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/eq2.png" width="200px">
<br>
と
<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/eq3.png" width="240px">
<br>
の積を計算するプログラムを作成する<br>
「array4.cpp」という名前で保存
```c++:array4.cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main(){
  int i,j,k;
  double sum = 0.0;
  double A[3][3] = {1.0, 0.2, 0.5,
                    0.3, 2.0, 0.8,
                    0.4, 0.9, 1.0};
  double B[3][3] = { 2.0, -0.3, 0.3,
                     0.4,  1.0, 0.6,
                    -0.4,  0.8, 3.0};
  double C[3][3];

  //calculate [A]*[B]
  for( i=0; i<3; i++ ){
    for( j=0; j<3; j++ ){
      sum = 0.0;
      for( k=0; k<3; k++ ){
        sum += A[i][k]*B[k][j];
      }
      C[i][j] = sum;
    }
  }

  //output [C]
  cout << "[C] = " << endl;
  for( i=0; i<3; i++ ){
    for( j=0; j<3; j++ ){
      cout << setw(10) << fixed << setprecision(2) << C[i][j];
    }
    cout << endl;
  }

  return 0;
}
```
* コメント文<br>
//の後<br>
/* と \*/ で囲まれた部分<br>
はコメント文として処理され，コンパイル時には無視される．<br>
* 行列の積を計算する部分<br>
for文が入れ子になっているので，順番に展開しながら見ていく．<br>
> i = 0<br>
>> j = 0<br>
>> sum = 0.0<br>
>>> k = 0<br>
>>>  sum += A[0][0]\*B[0][0] -> 2.0<br>
>>> k = 1<br>
>>>  sum += A[0][1]\*B[1][0] -> 2.08<br>
>>> k = 2<br>
>>>  sum += A[0][2]\*B[2][0] -> 1.88<br>
>> C[0][0] = sum -> 1.88<br>
>> <br>
>> j = 1<br>
>> sum = 0.0<br>
>>> k = 0<br>
>>>  sum += A[0][0]\*B[0][1] -> -0.3<br>
>>> k = 1<br>
>>>  sum += A[0][1]\*B[1][1] -> -0.1<br>
>>> k = 2<br>
>>>  sum += A[0][2]\*B[2][1] -> 0.3<br>
>> C[0][1] = sum -> 0.3<br>
>> <br>
>> j = 2<br>
>> 以下省略<br>

実行すれば
```
[C] =
      1.88      0.30      1.92
      1.08      2.55      3.69
      0.76      1.58      3.66
```
となる．

## 配列の宣言でできないこと
ソースファイル３や４では，3×3の行列であることが分かっていたが，配列の大きさを<br>
```c++
int m, n;

m = 3;
n = 5;

double A[m][n];
```
のように，変数を使って指定することはできない．コンパイルするとエラーがはきだされる．<br>
しかし，問題によっては配列の大きさを実行するたびに変えたいときもある．<br>
そのような場合は，*動的にメモリを確保* することによって実現できる．<br>
(動的なメモリ確保は後で説明します)
