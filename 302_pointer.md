# ポインタ
## ポインタとは
ポインタは，変数のアドレスを格納するためのもの<br>
`int *p;`のように「\*」をつけて宣言する<br>
```c++
int a = 123;
int *p;
p = &a;
```
とすると図-1のようにaには123という値が格納される．
aのメモリ上のアドレスを1000番地とすると，`p = &a`によってポインタ変数pにはaのアドレスである1000番地が格納される．<br>
<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/fig3.png" width="300px">
<br>
図-1 ポインタ変数<br><br>
このように，普通の変数に「&」をつけるとその変数のアドレスを示す．<br>
また，ポインタ変数の前に「\*」をつけるとそのアドレスに格納されている値を示す．例えば<br>
```c++
cout << hex << &a << endl;
cout << hex << p << endl;
cout << dec << *p << endl;
```
とすると，一行目ではaのアドレスが表示され，二行目ではポインタ変数pにaのアドレスが格納されているので，同じくaのアドレスが表示され，三行目ではポインタ変数pが指すアドレスに格納されている値が表示される．<br>

## ソースファイル１
2つの変数の値を入れ替える関数を作る<br>
「pointer1.cpp」という名前で保存
```c++:pointer1.cpp
#include <iostream>
using namespace std;

void swap( double, double );

int main(){
  double a, b;

  a = 1.5;
  b = 2.3;
  swap( a, b );

  cout << "a = " << a << ", b = " << b << endl;
  return 0;
}

void swap( double x, double y ){
  double z;
  z = x;
  x = y;
  y = z;
}
```
実行結果は，
```
a = 1.5, b = 2.3
```
となり，この関数では，aとbの値は入れ替わらない．<br>
なぜ入れ替わらないかを図-2を使って説明する．
<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/fig4.png" width="400px">
<br>
図-2 間違ったswap関数での処理の流れ<br><br>
main関数でswapを呼び出す前，aとbに値が代入されていて，それぞれ1000番地，1001番地に格納されているとする．<br>
次にswap関数が呼び出されたときには，仮引数x,yに実引数a,bの値が渡され，図-2の中央のような状態になる．「関数」で説明したように仮引数は実引数とは別物として用意されるため，仮引数は新しく用意されたメモリに格納される．<br>
swap関数の処理によって，仮引数であるx, yの値は交換されるが，a,bの値は変わらないままである．<br>
これは，仮引数を単にa,bに変更しただけでは解決しない．<br>

## ソースファイル２
ポインタを使って２つの変数の値を入れ替える関数を作る<br>
「pointer2.cpp」という名前で保存
```c++:pointer2.cpp
#include <iostream>
using namespace std;

void swap( double*, double* );

int main(){
  double a, b;

  a = 1.5;
  b = 2.3;
  swap( &a, &b );

  cout << "a = " << a << ", b = " << b << endl;
  return 0;
}

void swap( double* x, double* y ){
  double z;
  z = *x;
  *x = *y;
  *y = z;
}
```
実行結果は，
```
a = 2.3, b = 1.5
```
となりaとbの値が交換されていることがわかる．<br>
ソースファイル１との違いを説明する．<br>
main関数でswapを呼び出す前，aとbに値が代入されていて，それぞれ1000番地，1001番地に格納されているのは，ソースファイル１と同様である．<br>
swap関数が呼び出されたときには，図-3にあるように，仮引数であるポインタ変数x, yに変数aのアドレス, 変数bのアドレスがそれぞれ渡される．
<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/fig6.png" width="400px">
<br>
図-3 正しいswap関数での処理の流れ１<br><br>
swap関数内の２行目`z = *x;`によって図-4のようにzにポインタ変数xが指すアドレスに格納されている値(\*x）が代入される．<br>
<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/fig7.png" width="400px">
<br>
図-4 正しいswap関数での処理の流れ２<br><br>
swap関数内の３行目`*x = *y;`によって図-5のようにポインタ変数xが指すアドレスに格納されている値(\*x)にポインタ変数yが指すアドレスに格納されている値(\*y)を代入する．<br>
<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/fig8.png" width="400px">
<br>
図-5 正しいswap関数での処理の流れ３<br><br>
最後にswap関数内の4行目`*y=z;`によって図-6のようにポインタ変数yが指すアドレスに格納されている値(\*y)にzを代入する．<br>
すると，図-6の中央部分のように変数a,bの値が無事に交換される．
<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/fig9.png" width="400px">
<br>
図-6 正しいswap関数での処理の流れ４<br><br>

## ソースファイル３
ポインタを使うと，戻り値がなくても計算結果を得ることができる<br>
「pointer3.cpp」という名前で保存
```c++:pointer3.cpp
#include <iostream>
using namespace std;

void cal( double, double, double*, double* );

int main(){
  double a, b, c, d;

  a = 1.5;
  b = 2.3;
  cal( a, b, &c, &d );

  cout << a << " + " << b << " = " << c << endl;
  cout << a << " - " << b << " = " << d << endl;
  return 0;
}

void cal( double x, double y, double* sum, double* dif ){
  *sum = x+y;
  *dif = x-y;
}
```
