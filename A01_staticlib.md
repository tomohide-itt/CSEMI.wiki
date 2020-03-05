# 静的ライブラリ
ライブラリとは，複数のアプリケーションで使われる共通の機能をまとめたものであり，「静的ライブラリ」と「共有ライブラリ」がある．<br>
静的ライブラリは，リンク時に実行可能ファイルに結合されるライブラリである．実行可能ファイルに静的ライブラリが結合されるので，ファイルサイズが大きくなるが，実行可能ファイルさえあればプログラムを実行できる．<br>
共有ライブラリは，リンク時にはリンクに必要な情報のみを実行ファイルに結合し，実際のリンクは実行時に結合されるライブラリである．実行可能ファイルのサイズは小さくなるが，共有ライブラリが実行ファイルからアクセスできる場所にないとプログラムが実行できない．<br>
静的ライブラリは，スタティックライブラリとも呼ばれ，Windowsにおける拡張子は.lib，Linuxにおける拡張子は.aである．<br>
共有ライブラリは，ダイナミックライブラリ，動的ライブラリとも呼ばれ，Windowsにおける拡張子は.dll，Linuxにおける拡張子は.soである．<br>
ここでは，WindowsでMinGWを用いた静的ライブラリについてのみ述べる．<br>

## 静的ライブラリの作成例
ある二つの数値を足すプログラムを作成する．足し算を返す関数は「sum.h」「sum.cpp」に書き，実際に足し算をして結果を表示するのは「main.cpp」で行う．これらのファイルを「staticlib_test」というディレクトリに置く．
```
staticlib_test\
 |--main.cpp
 |--sum.h
 |--sum.cpp
```
それぞれのファイルは，<br>
「sum.h」
```c++
#ifndef SUM
#define SUM
double sum(double,double);
#endif
```
「sum.cpp」
```c++
#include "sum.h"

double sum( double x, double y ){
  return x+y;
}
```
「main.cpp」
```c++
#include <iostream>
#include "sum.h"
using namespace std;

int main(){
  double c = sum( 1.5, 2.4 );
  cout << c << endl;
  return 0;
}
```
である．<br>
### 静的ライブラリをコマンドで作成
静的ライブラリは，arコマンドでオブジェクトファイル（やヘッダファイル）をまとめることによって作成される．
今回は，一つだけである．<br>
コマンドプロンプトでstaticlib_testに移動し，以下のように「sum.o」というオブジェクトファイルを作成する．
```
g++ -c sum.cpp
```
次にarコマンドで静的ライブラリを作成する．
```
ar r libsum.a sum.o
```
静的ライブラリの名前には必ず頭に「lib」をつける．rはオプションである．
### 実行可能ファイルをコマンドで静的オブジェクトとリンクさせて作成
以下のようにコンパイルリンクする
```
g++ main.cpp -L. -lsum -o main
```
-Lは，ライブラリのあるパスを指定するオプションであり，'-L.'で現在のディレクトリを指定している<br>
`-lsum`は，リンクするライブラリを示すものであり，静的ライブラリ名「libsum.a」のlibを外して-lをつけて指定する．<br>
main.cppの後に書かないとエラーになる．<br>
## cmakeを使ったコンパイルリンク（ビルド）
先の例のように単純な構造のプログラムであれば，コマンドでコンパイルリンクがそんなに手間ではないが，たくさんのファイルがあるプロジェクトでは，手作業でやっていられない．<br>
cmakeとはビルド自動化のためのソフトウェアであり，ディレクトリ毎にビルドプロセスを制御するための設定ファイルを置いておけば，ビルドを自動化できる．<br>
cmakeがない場合は，ダウンロードしてパスを通しておく．<br>
先ほどと同じファイル構成でcmakeを使ったビルドについて述べる．<br>
先ほどのファイルを「cmake_test1」というディレクトリに置く．
ここにcmakeの設定ファイルとして「CMakeLists.txt」も追加する．
```
cmake_test1\
 |--main.cpp
 |--sum.h
 |--sum.cpp
 |--CMakeLists.txt
```
「CMakeLists.txt」
```
cmake_mininum_required( VERSION 3.16 )
project( cmake_test1 CXX )
add_library( sum STATIC sum.cpp )
add_executable( main main.cpp )
target_link_libraries( main sum )
```
のように書く．<br>
`cmake_mininum_required( VERSION 3.16 )`は，CMakeのバージョンを設定している．これより前のバージョンのCMakeははじかれる．インストールしたCMakeのバージョンを書いておけば良い．<br>
`project( cmake_test1 CXX )`は，プロジェクト名と使用言語の設定
`add_library( sum STATIC sum.cpp )`で，sum.cppをコンパイルして，libsum.aという静的ライブラリを作成．1つめはライブラリ名であるが，冒頭のlibと拡張子は省略する．STATICは静的ライブラリであることを示す<br>
`add_executable( main main.cpp )`main.exeという実行ファイルをmain.cppから作成．<br>
`target_link_libraries( main sum )`main.exeを作成すr際にlibsum.aをリンク．ここでも冒頭のlibと拡張子は省略する．<br>
これでビルドをする準備ができた．<br><br>
ビルドを行うといろいろなファイルが作成されてしまうので，buildというディレクトリを作成してその中でビルドを行う．
```
mkdir build
cd build
cmake -G "MinGW Makefiles" ..
cmake --build .
```
すると「main」という実行可能ファイルが作成される．<br>
`cmake -G "MinGW Makefiles" ..`でコンパイルリンクを行うための規則が書かれたMakefileが生成される．<br>
`cmake ..`でも良いが，使っている端末の最新のコンパイラを使うことになるので，-G オプションでMinGWを指定している．設定ファイルCMakeLists.txtは現在のディレクトリの１つ上にあるので，`..`をつけている．<br>
`cmake --build .`でMakefileに従ってビルドを行う．Makefileはこのディレクトリにあるので，`.`を指定している．<br>
ディレクトリ名に*日本語が含まれていると失敗する*ことがあるので注意
## ソースファイルが階層化されて配置されている場合
先ほどと同じファイルと引き算を返す関数が記述された「dif.h」[dif.cpp]を以下のように「cmake_sub」フォルダ以下に配置する．
```
cmake_test1\
 |--main.cpp
 |
 |--sum\
 |   |--sum.h
 |   |--sum.cpp
 |
 |--dif\
 |   |--dif.h
 |   |--dif.cpp
```
「sum.h」[sum.cpp]は変更なし<br>
「dif.h」<br>
```c++
#ifndef DIF
#define DIF

double dif( double, double );

#endif
```
「dif.cpp」<br>
```c++
#include "dif.h"

double dif( double x, double y ){
  return x-y;
}
```
「main.cpp」<br>
```c++
#include <iostream>
#include "sum.h"
#include "dif.h"
using namespace std;

int main(){
  double c = sum( 1.5, 2.4 );
  double d = dif( 3.4, 1.5 );
  cout << c << endl;
  cout << d << endl;
  return 0;
}
```
それぞれの階層にCMakeの設定ファイルを置く
```
cmake_test1\
 |--main.cpp
 |--CMakeLists.txt
 |
 |--sum\
 |   |--sum.h
 |   |--sum.cpp
 |   |--CMakeLists.txt
 |
 |--dif\
 |   |--dif.h
 |   |--dif.cpp
 |   |--CMakeLists.txt
```
「cmake_test1\CMakeLists.txt」は,
```
cmake_test1\
cmake_minimum_required( VERSION 3.16 )
project( cmake_sub CXX )
add_subdirectory( sum )
add_subdirectory( dif )
add_executable( main main.cpp )
target_link_libraries( main sum dif )
```
「cmake_test1\sum\CMakeLists.txt」
```
add_library( sum STATIC sum.cpp )
target_include_directories( sum INTERFACE ${PROJECT_SOURCE_DIR}/sum )
```
「cmake_test1\dif\CMakeLists.txt」
```
add_library( dif STATIC dif.cpp )
target_include_directories( dif INTERFACE ${PROJECT_SOURCE_DIR}/dif )
```
のようにすれば，cmakeによってビルドができる．
