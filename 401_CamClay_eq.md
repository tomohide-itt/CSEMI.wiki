# カムクレイモデルの応力-ひずみ関係
## 弾塑性構成関係式
構成関係式は以下の通りである．<br>
ひずみの弾塑性分解：<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/eq4.png" height="25px">
<div style="test-align:right;">(1)</div>

```c++
int a[3] = {1, 2, 3};
```
のように宣言したとき，図-1のように配列名 a は　a[0] があるアドレスを指す．<br>
<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/fig11.png" width="300px">
<br>
図-1 配列とポインタの関係<br><br>
a[1]やa[2]のアドレスを示すポインタは，それぞれ(a+1), (a+2)である．<br>
したがって，以下のような関係がある．<br>
a   &a[0]  -> 1000番地<br>
a+1 &a[1]  -> 1001番地<br>
a+2 &a[2]  -> 1002番地<br>
\*a      a[0]  -> 1<br>
\*(a+1)  a[1]  -> 2<br>
\*(a+2)  a[2]  -> 3<br>
<br>
配列を関数に渡したいときには，この性質を利用する．（配列の先頭のアドレスを渡せば，その配列の各要素を参照できる）<br>

## ソースファイル１
２つのベクトルの足し算をする関数を作る<br>
「pointer4.cpp」という名前で保存
```c++:pointer4.cpp
#include <iostream>
using namespace std;

void addvec( double*, double*, double* );

int main(){
  int i;
  double a[3] = {1.0, 2.0, 3.0};
  double b[3] = {1.5, 2.0, 2.5};
  double c[3];

  addvec( a, b, c );

  for( i=0; i<3; i++ ){
    cout << "c[" << i << "]=" << c[i] << endl;
  }
  return 0;
}

void addvec( double* v1, double* v2, double* res ){
  int i;
  for( i=0; i<3; i++ ){
    res[i] = v1[i] + v2[i];
  }
}
```
引数として渡すのはポインタである．<br>
main関数で`addvec( a, b, c );`のようにaddvec関数を呼び出している．ここで実引数は配列名となっているので，それぞれa[0]を指すポインタ，b[0]を指すポインタ，c[0]を指すポインタである．<br>
addvec関数内では，[]を使って各配列の要素を参照できる．
実行すれば，
```
c[0]=2.5
c[1]=4
c[2]=5.5
```
となる
