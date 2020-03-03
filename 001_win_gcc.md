# Windowsでgcc・g++を使う

## はじめに
プログラムが書かれたソースファイルはコンパイルしないと使えない．
コンパイルをすると実行可能ファイルが得られる．
コンパイラはコンパイルを行うためのものである．
C言語用のコンパイラには，無償・有償のものを含めて数多く存在しているが，ここではUnix系OSで良く利用されているgcc(g++)をWindowsから使用するための説明をする．

## MinGWのダウンロード
MinGWの公式サイト：[http://www.mingw.org](http://www.mingw.org) にアクセス<br>右上の「Downloads」をクリック<br>「MinGW-get-setup.exe」をクリックしてダウンロード

## MinGWのインストール
ダウンロードした「MinGW-get-setup.exe」をクリック<br>指示に従ってインストールを行う<br>インストールの途中で「MinGW installation Manager」が出てくるので
* mingw32-base-bin
* mingw32-gcc-g++-bin

を右クリックしてMark for installationを選択 <br>ツールバーの「Installation」->「Apply Changes」<br>これでインストール作業は終了

## PATHを通す
