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
