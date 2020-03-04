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
aのメモリ上のアドレスを1000番地とすると，'p = &a'によってポインタ変数pにはaのアドレスである1000番地が格納される．<br>
<br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/fig3.png" width="400px">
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
