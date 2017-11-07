# 高度な使い方

## ジャストインタイムコンパイル

JITを有効にする場合はconifgureに--with-jitオプションを付けてコンパイルしてください。クラスファイルのバイトコードがClover2のクラスファイルのコンパイル時にネイティブコードにコンパイルされてダイナミックライブラリが作られます。Clover2は実行時にはネイティブコードにはコンパイルしていません。その為Clover2のJITは高速です。JITというより単なるネイティブコードコンパイラという方が正しい呼び方だとは思います。速度的にはバイトコードの3倍程度の速度がでます。ただし、ダイナミックライブラリによって実行されているため$HOME/.clover2を環境変数LD_LIBRARY_PATHに含めてください。ダイナミックライブラリの検索パスに追加しないとダイナミックライブラリが検索されないためバイトコードによって実行されてしまいます。ユーザーが作ったクラスファイルを$HOME/.clover2に登録する場合、lib[クラス名].so, lib[クラス名].so.1.0.0も$HOME/.clover2にコピーしてください。ユーザーが作ったクラスもネイティブコードによって実行されます。

## 対話的なプログラムの実行

iclover2というコマンドを実行すると起動されます。対話的にコマンドを実行でき、コマンドは内部的にコンパイルされて、その仮想マシン用のバイナリがiclover2に含まれた仮想マシンによって実行されます。

> &gt; 1+1; 2*4<br>
> 2<br>
> 8<br>

> &gt; "ABC".append("DEF")<br>
> ABCDEF<br>

> &gt; a:=2<br>
> 2<br>
> &gt; a*2<br>
> 4<br>

外部コマンドも簡単に呼び出すことができ端末制御するコマンド、lessやvimなども実行することができます。

> &gt; pwd()<br>
> /home/ab25cq<br>
> &gt; pwd().toString().subString(1,5).toCommand().less()<br>
> home/<br>

ジョブコントロールもできvimやlessなどが実行されているときにCTRL-Zを押すとプログラムがサスペンド（一時停止）されてiclover2に制御が戻ります。
もし制御をサスペンド（一時停止）されたプログラムに戻したいときは

> &gt; Clover.jobs.items(0).forground()<br>

とすれば制御を戻すことができます。0はジョブの番号で複数のプログラムをサスペンドできるので番号で特定のプログラムを指定します。
ジョブの一覧を見たいときは

> &gt; Clover.jobs<br>

と実行すれば一時停止しているプログラムの一覧がリストで返されます。
つまりサスペンドするとJob型のインスタンスがClover.jobsというリストに追加されているということです。
もし詳しい動作が見たい方でUNIXのCが分かる方ならCommand.clcというソースファイルを見れば、内部的にどうなっているかわかると思います。<br>
端末制御するプログラムの一覧はCommand.controllingTerminalProgramsというEqualableList&lt;String&gt;に入っています。もし追加したい場合はこのリストにプログラム名を追加してください。

> &gt; vim("MyOwnLibrary2.clc")<br>
> include "MyOwnLibrary.clc"<br>
> class Command<br>
> {<br>
> 　　def initialize():static {<br>
> 　　　　inherit();<br>
> 　　　　Command.controllingTerminalPrograms.add("mfler4");<br>
> 　　　　Command.controllingTerminalPrograms.add("xyzsh");<br>
> 　　}<br>
> }<br>

などとして追加することができます。強制的に端末制御させたい場合は"--controlling-terminal"という引数をつければ可能です。例えば

> &gt; make("--controlling-terminal").toBool() && make("--contorlling-terminal", "install").toBool()<br>

などと実行すればmakeは端末制御をしつつtoBool()で戻り値を得ることができます。<br>

エラー出力はデフォルトでは次のメソッドに渡されませんが、"--getting-stderr"という引数をつければ可能です。例えば

> &gt; make("--getting-stderr").head()<br>

などと実行すればmakeの標準出力とエラー出力両方がhead()で処理されます。<br>

カレントディレクトリのプログラムを実行したい場合はSystem.system()を使ってください。例えば./configure --with-debug --prefix=$HOMEなら

> System.system("./configure --with-debug --prefix=$HOME")<br>

などとします。<br>

TABキーを押すと文脈によって入力の補助（補完）ができ、コマンド名の補完やメソッド名の補完、ファイル名の補完も使うことができます。

> &gt; 1.[TABキー]<br>
> Integer型のメソッド一覧<br>
> &gt; 123.toString().[TABキー]<br>
> String型のメソッド一覧<br>
> &gt; ls[TABキー]<br>
> lsと名前の付くコマンドの一覧<br>
> &gt; ls("src/ma[TABキー]<br>
> src/main.c"などとファイル名が入力補助される<br>

対話的に使え、外部コマンドが簡単に実行できるため便利に使えると思います。

## シェルモード

後からの追加ですが対話的なプログラムの実行時に便利なようにシェルのような記述も行えます。
（どうしてもClover2の文法ではタイプ数が多くなるため何度も実行するvimなどのコマンドでは不便なため)

ls -al src/main.cなども実行できます。

> &gt; ls -al main.c<br>
> -rw-r--r-- 1 ab25cq ab25cq 1098 Sep 23 10:46 src/main.c<br>

cd, fg, jobsなどのシェルのコマンドも入ってます。Commandクラスのメソッドとなってます<br>

グロブも使えます。

> &gt; egrep main src/\*.c<br>
> src/compiler.c:int main(int argc, char** argv)<br>
> src/interpreter.c:int main(int argc, char** argv)<br>
> src/main.c:int main(int argc, char** argv, char* const * envp)<br>

パイプも使えます。

> &gt; ls -al | less<br>

内部的には全てCommandクラスのメソッドに変換されています。単なる糖衣構文です。

> &gt; echo $HOME<br>
> /home/ab25cq<br>

環境変数の展開もします。

> &gt; egrep "str str" src/*.c<br>
> &gt; egrep str\ str src/*.c<br>
> &gt; egrep 'str str' src/*.c<br>

クォートもあります。

> &gt; make &amp;&amp; make install &amp;&amp; make test<br>

&amp;&amp;や||などもあります。

> &gt; ./configure --with-optimize<br>

カレントディレクトリと親ディレクトリのみパスによるコマンドの実行ができます。/usr/bin/bashなどは実行できません。
(正規表現と文法が重なるため)
その場合はbashやzshやyashを実行してシェル上で実行するか、System.system("/usr/bin/bash")などとしてください。

シェルモードはあくまでおまけです。シェルはやっぱりちゃんとしたシェルを使ってください。個人的にシェルの代わりに使うために作っている機能です。

[<< 前 ライブラリリファレンス](libraries) [>> 拡張ライブラリ](extension)
