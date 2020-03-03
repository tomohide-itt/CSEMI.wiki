# C++の入出力
## ソースファイル
２つの値を入力して，その四則演算をするプログラムをc++で作成する．<br>
「io.cpp」という名前で保存

```c++:io.cpp
#include <iostream>

int main(){
  double a, b;

  std::cout << "input a>";
  std::cin >> a;
  std::cout << "input b>";
  std::cin >> b;

  std::cout << "a+b=" << a+b << std::endl;
  std::cout << "a-b=" << a-b << std::endl;
  std::cout << "a*b=" << a*b << std::endl;
  std::cout << "a/b=" << a/b << std::endl;

  return 0;
}
```

## コンパイル
c++なので，gccではなくg++でコンパイルを行う．<br>
```
g++ io.cpp -o io
```

## ソースファイルの解説
### 入出力
```c++
  std::cout << "input a>";
```
は，
```c
  printf( "input a>" );
```
と同じ．
<br>
```c++
  std::cin >> a;
```
は，
```c
  scanf( "%lf", &a );
```
と同じ．書式指定子が必要ない
<br>
「std::endl」は改行を表す
```c++
  std::cout << "a+b" << a+b << "\n"
```
と書いても同じ．

### 名前空間
coutやcinの前についている「std」は「名前空間(name space)」と呼ばれるものである．<br>
coutやcinは名前空間「std」に記述されている<br>
次のように冒頭に「std」を使用することを宣言すれば，省略可能
```c++
#include <iostream>
using namespace std;

int main(){
  double a, b;

  cout << "input a>";
  cin >> a;
  cout << "input b>";
  cin >> b;

  cout << "a+b=" << a+b << endl;
  cout << "a-b=" << a-b << endl;
  cout << "a*b=" << a*b << endl;
  cout << "a/b=" << a/b << endl;

  return 0;
}
```
