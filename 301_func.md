# 関数
良く使う処理は関数を使うと便利
## ソースファイル１
2つの値を足し算するプログラム<br>
「func1.cpp」という名前で保存
```c++:func1.cpp
#include <iostream>
using namespace std;

double sum( double x, double y );

int main(){
  double a, b, c;

  a = 1.5;
  b = 2.3;
  c = sum( a, b );

  cout << a << " + " << b << " = " << c << endl;
  return 0;
}

double sum( double x, double y ){
  double z;
  z = x + y;
  return z;
}
```
### 関数の書き方
関数には，図-1のように戻り値のデータ型，関数名，引数（仮引数）と関数で行う処理を記述する．<br>
<br><br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/fig1.png" width="400px">
<br>
図-1 関数の書き方<br><br>
関数を呼び出したときの流れを図-2に示す．<br>
<br><br>
<img src="https://raw.github.com/wiki/tomohide-itt/CSEMI/images/fig2.png" width="400px"><br>
図-2 関数呼び出し<br><br>
main関数内から呼び出されたsum関数は実引数としてaとbがある．このa, bを仮引数x, yに渡し，関数内に書かれた処理に従って計算された結果を呼び出し元に返す．main関数内で返された値をcに代入している．<br>
このように実引数と仮引数は，基本的には別物なので，変数名を一致させなくても良い．（させても良い）<br>
関数内で宣言された変数は，関数内でしか有効でない「ローカル変数」なので，他の関数で宣言された変数と同じ名前を使用しても良い．
### 関数のプロトタイプ宣言
ソースファイル１のmain関数の前に
```
double sum( double x, double y );
```
という部分があるが，これが関数のプロトタイプ宣言である．<br>
コンパイルは上から順番に行われていくため，関数のプロトタイプ宣言なしにメイン関数内で呼び出されると存在しない関数として認識され，エラーになる．<br>
プロトタイプ宣言をしないで，
```c++
double sum( double x, double y ){
  ・・・
}

int main(){
  ・・・
  c = sum(a,b);
  ・・・
}
```
のようにmain関数の前に関数の実体を書けば問題なくコンパイルされる．<br>
また，プロトタイプ宣言では
```c++
double sum( double, double );
```
のように仮引数の変数名は省略できる．<br>
## ソースファイル２
2つの値を足し算するプログラムを少し変更<br>
「func2.cpp」という名前で保存
```c++:func2.cpp
#include <iostream>
using namespace std;

double sum( double, double );

int main(){

  cout << "4.2 + 1.5 = " << sum(4,2, 1.5) << endl; //こんな使い方もできる
  return 0;
}

double sum( double x, double y ){
  return x+y;
}
```
関数の書き方を少し変更した．この例のように書いてもソースファイル１のsum関数と同じ機能がある．<br>
## ソースファイル３
戻り値がない関数も定義することができる．ここでは例としてある数値を渡してコマンドプロンプトに出力する関数を作る．<br>
「func3.cpp」という名前で保存
```c++:func3.cpp
#include <iostream>
using namespace std;

double sum( double, double );
void show( int );
void show( double );

int main(){
  int a = 123;
  double b;

  b = sum(123.0, 0.456);
  show( a );
  show( b );
  return 0;
}

double sum( double x, double y ){
  return x+y;
}

void show(int i){
  cout << i << endl;
}

void show(double d){
  cout << d << endl;
}
```
戻り値が必要ない関数は「void」型とする．<br>
ここでは，`void show(int)`と`void show(double)`という同じ名前の関数が２つあるが，同じ関数名であっても引数のデータ型，個数が違えば異なる関数として認識される．<br>
関数のオーバーロードという．
