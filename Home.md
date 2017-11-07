Welcome to the clover2 wiki!

# 始めに。

Clover2を使い始めようとするあなたへ。この言語はJavaやC#と同じようにコンパイラと仮想マシンによって構成されます。
コンパイルをするためコンパイル時に型チェックを行うことができます。
そのうえでRubyのような使いやすいライブラリを使うことができるように設計されています。
正規表現やlambda、closureなどは第一級クラスオブジェクトです。リテラルでも使うことができ、メソッドの引数としても渡せます。
プリミティブな配列もありますが、ListやHashもリテラルで使うことができます。
まあ、簡単に言うとRubyみたいな使い勝手を持ったJavaのような感じです。
まだまだライブラリは整備されてませんが、サーバーの管理に気軽に使ってもらえると嬉しいです。

# サポートしている機能
1. プリミティブクラスと普通クラスの2種類あり、プリミティブクラスはヒープを使いません。メソッド呼び出しも無く演算子のみサポートしていてプリミティブクラスの値への処理は高速です。しかしboxingやunboxingがありプリミティブクラスにメソッドコールを行ったときやコンテナライブラリに値を追加する場合などはboxingされてプリミティブクラスの使いずらさを軽減しています。逆に演算子の対象になった場合はunboxingされます。
2. 関数型言語のようにLambdaやclosureは第一級オブジェクトです。正規表現も第一級オブジェクトです。
3. 簡易なGenericsがあります。JavaのGenericsを簡素にしたようものです。コンパイル時のみGenerics情報があり、実行時には消えているので効率的です。
4. 簡略化のために継承はありません。インターフェースとクラスとモジュールのみあります。そのためインターフェースに対するメソッド呼び出し以外はすべてコンパイル時にメソッドが特定でき効率的です。継承の代わりに使える機能として移譲を言語でサポートしています。
5. オープンクラスです。組み込みのクラスを含む全てのクラスに後からメソッドやフィールドを追加することができます。同名のメソッドを定義することができ、mixin-layersスタイルのような差分プログラミングをすることができます。
6. インタプリタもあります。外部コマンドも簡単に実行でき、clover2のメソッドとも簡単に混ぜることができます。

> &gt; ls().grep("main.c").toString().scan(/./).join("+").toCommand().less()<br>
> m+a+i+n+.+c<br>

とless外部コマンドで表示される。
メソッド名や外部コマンド名、ファイル名の補完もされます。JavaのIDEやPowerShellと同じく文脈に沿った補完を行います。

7. --with-jit指定を./configureにつけるとLLVMによるJITが有効になります。処理速度が向上します。大体3倍速くらいです。内部的にはClover2のソースファイルのコンパイル時にJITコンパイルしてダイナミックライブラリを作っているのでJITというよりネイティブコードコンパイラと言っても良いかもしれません。

8. シェルのような記述もできREPLをシェルの代わりに使うことができます。補完もシェルと同等の機能があります。ジョブコントロールも行うためfgやjobsなども動きます。ただしシェルよりは機能は限定的です。

> &gt; ls -al | less<br>
> &gt; egrep str src/*.c<br>
> &gt; make && make install && make test<br>
> &gt; ./configure --prefix=$HOME --with-optimize --with-interpreter<br>

9.メソッドブロックで引数や戻り値の型推論を行います。以下のようなコードが動きます。

> &gt; a:SortableList<String> = slist{1,2,3}.map { it.toString(); }<br>

# 目次

* [サンプルコード](#サンプルコード)<br>
* [動作環境](#動作環境)<br>
* [依存ライブラリ](#依存ライブラリ)<br>
* [コンパイル](#コンパイル)<br>
* [とりあえず動かしてみよう](#とりあえず動かしてみよう)<br>
* [ライセンス](#ライセンス)<br>
* [ソースコード](#ソースコード)<br>
* [クラスファイルの登録](#クラスファイルの登録)<br>
* [変数と関数について](#変数と関数について)<br>
* [条件分岐と演算子](#条件分岐と演算子)<br>
* [論理演算子](#論理演算子)
* [ビット演算子](#ビット演算子)
* [条件演算子](#条件演算子)
* [ループ](#ループ)
* [ブロック](#ブロック)
* [コメント](#コメント)
* [アノテーション](#アノテーション)
* [フリーフォーマット](#フリーフォーマット)
* [プリミティブクラス](#プリミティブクラス)
* [数の表現](#数の表現)
* [クラス](#クラス)
* [クラスフィールドとクラスメソッド](#クラスフィールドとクラスメソッド)
* [ジャストインタイムコンパイル](#ジャストインタイムコンパイル)
* [拡張ライブラリ](#拡張ライブラリ)
* [文字列クラス](#文字列クラス)
* [文字列への式の埋め込み](#文字列への式の埋め込み)
* [配列](#配列)
* [コンテナライブラリ](#コンテナライブラリ)
* [boxingとunboxing](#boxingとunboxing)
* [プリミティブ型とスペシャルフィールド](#プリミティブ型とスペシャルフィールド)
* [スペシャルメソッド](#スペシャルメソッド)
* [インターフェース](#インターフェース)
* [オブジェクトクラス](#オブジェクトクラス)
* [移譲](#移譲)
* [モジュール](#モジュール)
* [ジェネリクス](#ジェネリクス)
* [メソッドジェネリクス](#メソッドジェネリクス)
* [アノニマウスクラス](#アノニマウスクラス)
* [グローバルクラス](#グローバルクラス)
* [dynamic_class](#dynamic_class)
* [コマンドクラス](#コマンドクラス)
* [オープンクラスとincludeとmixin-layersスタイルコーディング](#オープンクラスとincludeとmixin-layersスタイルコーディング)
* [pointerクラス](#pointerクラス)
* [lambdaクラス](#lambdaクラス)
* [lambdaクラスの糖衣構文](#lambdaクラスの糖衣構文)
* [関数](#関数)<br>
* [型推論](#型推論)<br>
* [return文の省略](#return文の省略)<br>
* [メソッドブロックの型推論](#メソッドブロックの型推論)<br>
* [regexクラス](#regexクラス)
* [ファイルクラス](#ファイルクラス)
* [パスクラス](#パスクラス)
* [ディレクトリクラス](#ディレクトリクラス)
* [バッファークラス](#バッファークラス)
* [対話的なプログラムの実行](#対話的なプログラムの実行)
* [シェルモード](#シェルモード)
* [ライブラリリファレンス](#ライブラリリファレンス)
* [あとがき](#あとがき)
* [言語仕様の変更点](#言語仕様の変更点)
* [現在](#現在)
* [作者の情報](#作者の情報)

# サンプルコード

> &gt; "A,B,C".split(/,/) {|str:String| return str.append("X"); }<br>
> { AX, BX, CX }

# 動作環境
64bitと32bitのINTELのCPUで動きます。ARMは筆者が環境を持っていないので動くかどうか分かりません。
あとはコンパイラにclangを使ってください。gccでも動作確認を行ってません。多少のCの知識があればgccでコンパイルさせることは
難しくないと思います。
つまり今どきのclangが入ったコンピュータ上で動くFedoraやUbuntu,もしくはDebianでの動作が望ましいということです。

# 依存ライブラリ
コンパイル前に依存しているライブラリの開発版のインストールが必要です。math, iconv,pcre,readlineの5つのライブラリが必要です。
Fedoraでしたら、ライブラリ名-develが開発版になります。Debian系(ubuntuなど)はライブラリ名-devのはずです。
詳しくは検索して調べてください。
あとコンパイルにはctagsが必要です。ctagsもインストールしてください。
ちなみにmathは数学用の関数、iconvは多言語化、pcreは正規表現, readlineはインタプリタのインターフェースです。
configureオプションに--with-jitしてジャストインタイムコンパイルを有効にする場合はLLVMが必要になります。筆者の環境では3.8です。4.0や5.0で動くかはわかりません。

ubuntuでは
sudo apt-get install clang<br>
sudo apt-get libpcre3-dev<br>
辺りが必要です。

# コンパイル
まずはソースコードを入手してください。

`git clone https://github.com/ab25cq/clover2.git`

で入手することができます。
`cd clover2`
として
`./configure --prefix=$HOME --with-optimize`
`make`
`make install`
としてください。~/bin/にcclover2やclover2が入ると思います。
もし管理者権限をお持ちならば
`./configure --with-optimize`
`make `
`sudo make install`
としてください。/usr/local/binにcclover2やclover2が入ります。
インタプリタが必要な場合は
`--with-interpreter`オプションを`./configure`に追加してください。iclover2という実行ファイル名でインタプリタが入ります。ただし、実行コードは微妙に遅くなります。(Signal Interprruptの判定がコードに埋め込まれるため)。正直誤差の範囲だと思いますが。
MethodのJust In Compileが必要になる場合は`--with-jit`オプションを`./configure`に追加してください。
環境の違いよって`--with-optimize`でセグメンテーション違反が出る場合は`--with-optimize`を外してみて実行してください。かなり処理速度が遅くなりますが、セグメンテーション違反がでなくなるかもしれません。

# ライセンス
GPLです。readlineがGPLなので、それを利用しているclover2もGPLとなっています。

# とりあえず動かしてみよう

> &gt; vim HelloWorld.cl<br>
> println("HELLO WORLD");<br>
> &gt; cclover2 HelloWorld.cl<br>
> &gt; clover2 HelloWorld.clo<br>
> HELLO WORLD<br>

クラスバージョンでは<br>

> &gt; vim HelloWorld.clc<br>
> class HelloWorld<br> 
> {<br>
>　   def fun():static {<br>
> 　　　　  println("HELLO WORLD");<br>
> 　　  }<br>
> }<br>
> &gt; cclover2 HelloWorld.clc<br>
> &gt; vim HelloWorld.cl<br>
> HelloWorld.fun();<br>
> &gt; cclover2 HelloWorld.cl<br>
> &gt; clover2 HelloWorld.clo<br>

です。

# ソースコード

clover2のソースコードには2種類あります。一つがクラスを定義したソースファイルで拡張子はclcとしてください。
<br>
> &gt; vim HelloWorld.clc<br>
> class HelloWorld {<br>
> 　　def printHelloWorld(): static {<br>
> 　　　　println("HELLO WORLD");<br>
> 　　}<br>
> }<br>
> &gt; cclover2 HelloWorld.clc<br>
<br>
> &gt; vim HelloWorld.cl<br>
> HelloWorld.printHelloWorld();<br>
> &gt; cclover2 HelloWorld.cl<br>
> &gt; clover2 HelloWorld.clo<br>
> HELLO WORLD<br>

のようになります。`cclover2 HelloWorld.clc`はHelloWorld.clclというクラスファイルを作ります。
`cclover2 HelloWorld.cl`はHelloWorld.cloという仮想マシン用の実行形式のファイルを作ります。
実行形式であるHelloWorld.cloを引数にclover2を実行すると実行されます。
2種類あるので、めんどくさいと思われるかもしれませんが、複雑なアプリケーションを作る場合はclcファイルを編集してクラスを作り
簡単なスクリプトを作りたいときはclファイルだけ編集することを想定してます。
なので、この例でいえば単にHELLO WORLDしたいだけなので

> &gt; vim HelloWorld.cl<br>
> println("HELLO WORLD");<br>
<br>
> &gt; cclover2 HelloWorld.cl<br>
> &gt; clover2 HelloWorld.clo<br>
> HELLO WORLD<br>

で大丈夫です。

# クラスファイルの登録

クラスファイルの検索パスはカレントディレクトリと$HOME/.clover2となります。どのディレクトリからでもクラスを参照したい場合はclclファイルを$HOME/.clover2にコピーしてください。あとJITを有効にしている場合はダイナミックライブラリのコピーも必要になります。lib[クラス名].so, lib[クラス名].so.1.0.0を$HOME/.clover2にコピーしてください。無くても動いてしまいますがJITが有効にならずに動いてしまいます。

# 変数と関数について

変数とはデータの入れ物です。アセンブラというコンピュータが直接理解できる機械語レベルではメモリを表します。
コンピュータとはもともと人間の知能を模すため作られたものですが（子供がいなかったイギリスのバベッジ夫妻が考えました）
人間にも記憶があるようにコンピュータにも記憶する場所があります。機械語レベルではメモリがそれを表します。
メモリとは記憶を格納するための場所でアドレスという番地（住所みたいなもの）に1か0かが格納されています。
1か0かが格納できればメモリと呼べます。今は電子的に1か0かを格納していますが、最初は歯車で表していたそうです。
変数はこのメモリのようにデータを記憶する場所で例えば

> a:int = 256;<br>

とclover2では書きますが、この場合aという名前の変数に256という数値が格納されます。
機械語レベルではaはある番地(8bitのコンピュータの場合16進数でいえば0x0000から始まり0xFFFFで終わります。)の別名で
そこに256という数値が格納されます。人間でいうとaという名前に256という数値を記憶するようなものです。
メモリは1か0かしか格納できないのですが、256は16進数では0xFFで2進数でいえば11111111で1か0かでも表現することができます。
intというのはデータの型で簡単にいうとデータの種類のことです。例えば文字列の場合

> b:String = "ABC"<br>

などと書き、文字列データ"ABC"をbという変数に格納します（記憶します）。
記憶すると何がうれしいかというとデータを処理するときに統一的に処理することができます。
例を出す前に関数のことも説明しておきます。関数とは手続きの単位です。ある定型処理に名前を付けて何度も使いまわしてやろうというものです。
例えば

> def show(name:String, age:int) {<br>
> 　　println(name);<br>
> 　　println(age.toString());<br>
> }<br>

と関数を定義すると

> show("Daisuke Minato", 39);<br>
> show("Yuka Minato", 38)<br>

などと呼び出すと一回showを作るだけで別のデータを何度も出力することができます。
関数には引数を取ることができ、引数は変数に格納されます。
上の例でいえばnameが第一引数で文字列型、ageが第二引数で数値型を表します。
printlnは文字列を表示する関数でnameという名前のデータをまず表示しています。
次にage、年齢を表示しています。.toString()は型変換を行うもので数値型を文字列型に変換しています。
ここでは深く考えないでください。
このプログラムの実行結果は

> Daisuke Minato<br>
> 39<br>
> Yuka Minato<br>
> 38<br>

です。プログラムはこのように変数と関数で出来上がっていています。このようなプログラミング方法を構造化プログラミングと呼びます。
その前は関数がなく、機械語を直接書いて上から下に処理する方式がとられていました。僕も最初はそのような言語から
プログラムを覚えました。最近の言語は構造化プログラミングが最低条件でもっと新しいパラダイムが出ています。
それがオブジェクト指向でclover2はオブジェクト指向言語です。
オブジェクト指向は関数やデータをクラスという一つまとめにして扱おうという考え方でできています。
あるデータというのは密接な関係をもつ関数が必ずあります。そのため、それをクラスでまとめてしまって
プログラムを書きやすくしたり読みやすくしようというものです。

# 条件分岐と演算子

変数には値が格納できると説明しましたが、ある値に対して特別な処理を行いたい場合条件分岐を使います。

> age:int = 39;<br>
> if(age >= 40) {<br>
> 　　println("40 age over");<br>
> }<br>
> elif(age >= 30) {<br>
> 　　println("30 age over");<br>
> } <br>
> else { <br>
> 　　println("You are young");<br>
> } <br>
> println("END");<br>

上記のようにif文を使います。ageという年齢を表す変数に39という数値型を入れてます。
もしこのageの値が40歳以上なら40 age overと出力されます。
30歳以上なら30 age overです。それ以外だとYou are youngと表示されます。この場合ageには39が入っているので30 age overと
表示されるはずです。
ageの後の>=は比較演算子で左右を比較して左のほうが大きければtrueを返します。もしif文の()の中がtrue(真)なら、そのあとの{}の中身が
実行されます。{}を実行したあとはelif, elseの部分は飛ばされて最後のprintln("END");の部分が実行されます。
もし、ageの値が41であれば、40 age overが実行されて、最後のprintln("END");が実行されます。elseはどのif文やelif文がtrueに
ならない場合(すべてがfalse(偽）の場合)に実行されます。
比較演算子には以下のものがあります。

> --- 比較演算子 ---<br>
> 演算子<br>
> a < b aはbより小さい<br>
> a <= b aはb以下<br>
> a > b aはbより大きい<br>
> a >= b aはb以上<br>
> a == b aとbは等しい<br>
> a != b aとbは異なる<br>

次は算術演算子の説明に入ります。算術演算子とは足し算や引き算のことで数値型の変数や値に対して計算を行うことができます。

> age:int = 39 + 10;<br>
> if(age >= 40) {<br>
> 　　println("40 age over");<br>
> }<br>
> elif(age >= 30) {<br>
> 　　println("30 age over");<br>
> } <br>
> else { <br>
> 　　println("You are young");<br>
> } <br>
> println("END");<br>

上の例をもう一度出してageの39に+ 10しています。そうするとageには49が入り、今度は40 age overが表示されるはずです。

> --- 算術演算子 ---<br>
> a + b aとbの足し算<br>
> a - b aからbを引いた結果を返す<br>
> a * b aとbの掛け算の結果を返す<br>
> a / b aとbの割り算<br>
> a % b aをb割り算してあまりの値<br>

ちなみに行末の;はclover2ではあってもなくても大丈夫です。ただC言語とか他の言語の場合、必要になることがあるので
慣習的に;をつける癖をつけておくほうが無難です。

if文には戻り値があります。以下のようなものです。

> &gt; a: int = if(true) { 123 };<br>
> 123<br>
> &gt; a<br>
> 123<br>

最後に実行された値を返します。

# 論理演算子

if文に2つの条件を付けたい場合などでは論理演算子を使います。

> age:int = 39 + 10;<br>
> if(age >= 40 && age <= 49) {<br>
> 　　println("forty (years of age)");<br>
> }<br>
> elif(age >= 30 && age <= 39) {<br>
> 　　println("thirty (years of age)");<br>
> } <br>
> else { <br>
> 　　println("You are young or old");<br>
> } <br>
> println("END");<br>

> a && b aとbが共に真の場合「真」<br>
> a || b aまたはbが真の場合「真」<br>
> !a aが偽の場合「真」、aが真の場合「偽」<br>

上の例だとage >= 30 && age <=39でage >= 30がtrueかつage <= 39がtrueになると式全体がtrueとなります。

# ビット演算子

ビット演算子はビット単位でデータを操作する演算子です。操作できる型は整数です。

> a & b aとbのビット単位のAND<br>
> a | b aとbのビット単位のOR<br>
> a ^ b aとbのビット単位の排他的OR<br>
> << 左シフト<br>
> a << b aをbビット分、左へシフト<br>
> a >> b aをbビット分、右へシフト<br>
> ~a aの各ビットを反転<br>

ビット演算子はローレベルの整数の処理を行う場合に使われます。あまり最初のうちは使わないでしょう。
バイナリファイルの処理やフラグの処理に使われます。
ANDは数値にビットが含まれているかどうかでよく使います。
ORは数値にビットを含める場合によく使います。
ビットの反転に&0xFFなどを取ればあるビットをなくすことができます。

# 条件演算子
> a ? b : c aが真ならbが実行、aが偽ならcが実行。<br>

> value:int = 128;<br>
> a:String = (value == 128?"ABC":"DEF);<br>
> a.println();<br>

"ABC"が出力されます。

# ループ

ループとはプログラムの流れを制御するためのものです。繰り返し処理を行いたい場合に使われます。
clover2にはwhile文とfor文があります。とりあえず、例を出します。

> i:int = 1;<br>
> while(i < 3) {<br>
> 　　println("HELLO LOOP");<br>
> 　　i++;<br>
> }<br>
> println("END");<br>

このプログラムはまず、変数iに1が入ります。そしてwhile文に入る前にwhile文のi < 3が実行されます。これがtrueなら
ループの中に入ります。{}の中のことです。そして、println("HELLO LOOP");でHELLO LOOPが実行されます。その後i++で
iに2が入ります。++とはインクリメント演算子で変数の値をプラス1します。その後はまたループの最初に戻ります。
i < 3が真ならもう一度ループを実行します。この場合iは2なので、もう一度実行されるでしょう。
ループの中をもう一度実行すると、こんどはiは3となっているはずです。今度のi < 3はfalseとなるのでループの中は実行されません。
最後のprintln("END");が実行されます。結局HELLO WORLDが3回表示されて、最後にENDが表示されるということですね。<br>
for文に移ります。

> for(i:int = 0; i<3; i++) {<br>
> 　　println("HELLO LOOP");<br>
> }<br>
> println("END");<br>

このプログラムの結果はさっきと全く一緒です。HELLO LOOPが3回表示されてENDが最後に表示されます。詳しく追っていくと、まずforの中のi:int = 0;が実行されます。そしてi<3が真ならループの中が実行されます。ループを実行した後はi++が実行されます。そしてi<3がtrueならまたループを実行します。i<3がfalseになったら、ループを抜けます。
<br>
ループの中でループを脱出したくなるときはbreak文を使います。僕がよく使うのは無限ループとbreak文です。while文の条件式に条件を明記しないことはあまりよくないと言われますが、僕は無限ループとbreak文のほうが読みやすいプログラムがある場合もあると考えてます。

> i:int = 0;<br>
> while(true) {<br>
> 　　if(i == 3) {<br>
> 　　　　break;<br>
> 　　}<br>
> 　　else {<br>
> 　　　　println("HELLO LOOP");<br>
> 　　　　i++;<br>
> 　　}<br>
> }<br>
> println("END");<br>

このプログラムも前のループの例と実行結果は全く同じでHELLO LOOPを3回表示して最後にENDを表示して終わります。このプログラムを説明します。まず、iに0が入ります。その後while文の条件式trueにきます。これが真ならループを実行します。もちろんtrueなので何度判定しても真です。if文の条件式i==3が実行されます。iは0なので偽ですのでelseの部分が実行されます。println("HELLO LOOP"); i++;です。iが1になりました。その後はまたwhile文の条件式にきます。trueなので、もう一度ループが実行されます。今度もiは1なのでelse文が実行されます。HELLO LOOPが表示されてiが2になります。そしてまたwhile文の条件式にきます。trueなので、もう一度ループが実行されます。iは2なのでelse文が実行されます。HELLO LOOPが表示されてiが3になります。今度もwhile文はtrueなのでもう一度ループが実行されます。if文のi == 3はtrueなのでif文のブロックが実行されます。break;です。すると今度はwhile文から脱出して、最後のprintln("END");が実行されます。このようにbreakは実行されるとループから脱出します。ちなみにC言語にはcontinue文というのもあるのですが、clover2にはありません。長らくC言語を使ってますが、僕は一度程度しかcontinue文を使ったことがないので、入れませんでした。ほとんどの場合はwhile,for,if,breakでプログラムの流れは制御できると思います。昔は行番号やラベルというものがあり、上から下にプログラムは実行されてループがなく、GOTO文というある特定の行番号へ移動する命令を使って流れを制御していました。現在はGOTO文の代わりにwhile,for,if,breakでプログラムの流れは制御できることが分かりGOTO文と行番号は廃止されてます。C言語にはラベルとgotoがありますが、clover2にはありません。goto文を使いたい場面はないことはないです。ループが2重にも3重にもなっていいて、その一番奥のループから脱出したい場合です。clover2にはgoto文がないので、この場合は困るかもしれません。一応以下のようにフラグを使って多重のループを脱出する方法があるので、そうしてください。

> flg_loop_out:bool = false;<br>
> value1:int = 128;
> for(i:int =0; i<3; i++) {<br>
> 　　for(j:int =0; j<3; j++) {<br>
> 　　　　for(k:int =0; k<3; k++) {<br>
> 　　　　　　if(value == 128) {<br>
> 　　　　　　　　flg_loop_out = true;<br>
> 　　　　　　　　break;<br>
> 　　　　　　}<br>
> 　　　　}<br>
> 　　　　if(flg_loop_out) {<br>
> 　　　　　　　break;<br>
> 　　　　}<br>
> 　　}<br>
> 　　if(flg_loop_out) {<br>
> 　　　　break;<br>
> 　　}<br>
> }<br>

ちょっとわかりずらいですがflg_loop_outがtrueになるとすべてのfor文から脱出ができます。

# ブロック

一つの式で幾つかの式を実行したい場合ブロックが便利です。以下のように使います。

> &gt; { println("HELLO"); println("HELLO"); println("HELLO"); }<br>
> HELLO<br>
> HELLO<br>
> HELLO<br>

最後に実行された値がブロックの戻り値です。

> &gt; a: int = { 123 };<br>
> 123<br>
> &gt; a<br>
> 123<br>

# コメント

/\*と\*/で囲まれた部分（複数行可能）がコメントになります。
あと一行のコメントは#から始まり行末(\n)までです。

> /\*<br>
>    Output Hello World Program<br>
> \*/<br>
> <br>
> println("HELLO WORLD");       # output HELLO WORLD<br>

コメントは実行されません。コンパイル時に削除されます。

# アノテーション

型名のあととメソッドの引数の後には@をつけることによってアノテーションをつけることが出来ます。
アノテーションはコメントの一種です。メソッドの引数に分かりやすいようにコメントをつけることが出来ます。
アノテーションは英数字と_を使うことが出来ます。

> def fun(str:String, number:int) {<br>
>     return str.append(number.toString());<br>
> }<br>
> fun("ABC"@str, 123@number);<br>
> def fun2(str:String@Nullable, p:pointer@int[]) {<br>
> /* 処理 */<br>
> }<br>
> a := new int[123];<br>
> fun2(null, &a);<br>

このように使います。

# フリーフォーマット

clover2はフリーフォーマットです。特に改行や空白には意味がありません。自由に改行や空白を入れてください。

# プリミティブクラス

> byte: 8bit符号付き数値型<br>
> ubyte: 8bit符号なし数値型<br>
> short: 16bit符号付き数値型<br>
> ushort: 16bit符号なし数値型<br>
> int: 32bit符号付き数値型<br>
> uint: 32bit符号なし数値型<br>
> long: 64bit符号付数値型<br>
> ulong: 64bit符号なし数値型<br>

数値型にはたくさん種類があります。主にデータの大きさによって判別できます。byte型は8bitで扱えるデータの大きさの数値型を扱うことができます。byteは符号付なので-128～127の数値を扱うことができます。ubyteは符号なしの8bitなので0～256の数値を扱うことができます。8bitとは何かというとメモリは1か0しか扱えないと言いましたが、8bitだと、このメモリを8つ使って数値を表現するという意味です。2進数でいうと11111111や01010101など8桁の数値を扱えるということです。ubyteだと最小値は00000000で最大値は11111111なので、これを16進数で表すと0x00から0xFFなので、扱える数は0～256まで扱えるということです。負数の表現はコンピュータによって違うことがあるかもしれませんが大体は最上位のビットが1なら負の数として扱うことが普通です。byteなら最小値が10000000で-128となり最大値が011111111が127となります。なのでbyteは-128～127までの数値を扱うことができるということです。

> float: 32bit符号付浮動小数点<br>
> double: 64bit符号付小数点<br>

floatは浮動小数点の型です。小数を使うことができます。doubleは64bit分のより細かな小数を使うことができます。値の表現はfloatは0.1fなど、doubleは0.11などです。floatの場合は小数にfをつけないといけません。

> pointer: アドレスを格納する型<br>

詳しくはまた後で説明しますがアドレスを扱うことができるプリミティブクラスです。clover2はポインタがあります。ポインタ操作はメモリが保護されていないので不正なアドレス操作はスクリプト自体がSegmentation Faultを起こし落ちます。（デバッグが難しいので修正は大変です）
バイナリ操作など以外では使わないほうが無難です。ただし、引数で関数の呼び出し側の値を変えたい場合（関数に2つ以上の戻り値が欲しい場合）などでは便利に使えます。例えば

> def fun(a:pointer@int):int {<br>
> 　　a->int = 345;<br>
> 　　return 123;<br>
> }<br>
> <br>
> value1:int = 0;<br>
> value2:int = 0;<br>
> value1 = fun(&value2)<br>
> value1.toString().println();<br>
> value2.toString().println();<br>

型の後の@はアノテーションといい単なるコメントです。この場合はpointerクラスは型チェックをしないのでint型のアドレスを渡してほしいという意味でアノテーションをつけています。このプログラムの出力は123と345になります。&value2でvalue2のアドレスを得ています。そのアドレスを関数に渡しa->intでint型の値として345を代入しています。するとfunに渡したvalue2に345が代入されます。value1は単に関数の戻り値を代入しているだけなので123が代入されます。この引数の渡し方をcall by refferenceといいます。普通の引数の渡し方はcall by valueといいます。

> char: 文字列型を格納する型<br>

文字を表す値を型です。値の表現は'A'や'あ'などです。clover2は文字や文字列をUTF32で表すため日本語の一文字もchar型として扱うことができます。

> a:char = 'A';<br>
> b:char = 'あ';<br>

> bool: 真偽値を格納する型<br>

真偽値を表す型です。trueかfalseが入ります。

プリミティブ型にメソッドコールを送ることはできません。演算子のみが対象となります。
もしプリミティブ型にメソッドコールを送ると後述するboxingという機能が働きラッパークラス（包み込むクラス）
にメソッドコールが送られます。
逆に非プリミティブ型に演算子を使うとunboxingされてプリミティブ型として演算されます。

# 数の表現

> 数値 123, 256など。10進数で数を表現します。<br>
> 0x数値 OxFF,0x11など。16進数で数を表現します。<br>
> 0数値 017, 011など。8進数で数を表現します。<br>
> 数値.数値f 1.1f, 2.2fなど。float型の小数を表します。<br>
> 数値.数値 1.1, 2.2など。double型の小数を表します。<br>
> 数値y 123yなど。byte型の数値を表します。<br>
> 数値uy 256uyなど。ubyte型の数値を表します。<br>
> 数値s 123sなど。short型の数値を表します。<br>
> 数値us　１２３usなど。ushort型の数値を表します。<br>
> 数値u 123uなど。uint型の数値を表します。<br>
> 数値l 123456lなど。long型の数値を表します。<br>
> 数値ul 123456ulなど。ulong型の数値を表します。<br>

# クラス

クラスはメソッドとフィールドの集合です。メソッドは手続きのことでクラスに属する関数のことです。フィールドはクラスに属する変数のことです。

以下のように定義します。

> class Student<br> 
> {<br>
> 　　name: String<br>
> 　　age: int<br>
> <br>
> 　　def initialize(name:String, age:int) { <br>
> 　　　　self.name = name;<br>
> 　　　　self.age = age;<br>
> 　　}<br>
> <br>
> 　　def getName(): String { <br>
> 　　　　return self.name;<br>
> 　　}<br>
> <br>
> 　　def getAge(): int {<br>
> 　　　　return self.age;<br>
> 　　}<br>
><br>
> 　　def show() {<br>
> 　　　　printf("name: %s\nage %s\n", array { self.name, self.age });<br>
> 　　}<br>
> }<br>
<br>

classの後にクラス名が来ます。クラスとは機能の集合で変数の型でもあります。プログラムの部品と考えることもできます。
クラスはフィールドとメソッドの集合です。上の例でいえばnameとageがフィールドです。データの入れ物と考えるとわかりやすいと思います。
このクラスの場合は学生のデータを表しています。nameに文字列型で名前をageに数値型で年齢を入れることができます。
メソッドはdefの後にメソッド名を書き、引数を()の中に書きます。メソッドとはプログラムのことで命令を順次書いていきます。
initializeメソッドは特別なメソッドでクラスのインスタンス（実態）を初期化するときに呼ばれます。
逆にfinalzieメソッドを定義するとインスタンスが破棄されるときに呼ばれます。
Stundentクラスのインスタンスは以下のように作ります。

> student_a:Student = new Student("Daisuke Minato", 39);<br>
> student_b:Student = new Student("Yuka Minato", 38);<br>

student_aはDaisuke Minatoという学生のデータを表し、student_bはYuka Minatoという学生のデータを表します。
この時def initializeで定義した初期化用のメソッドが呼ばれます。内容は"Daisuke Minato"と39などの引数を
インスタンスのフィールドに保存しています。selfというのはそのインスタンスをあらわします。
この場合、そのインスタンスのフィールドのnameとageに引数の内容を代入しています。
メソッドが返す値の型は:の後に書きます。戻り値がない場合は:がいりません。
作られたインスタンスに対してメソッドを呼ぶには

> student_a.show();<br>
> student_b.show();<br>

などとします。この場合はshowの中でデータをprintfで表示しているので学生のデータの内容が表示されます。
<br>
他の言語と違いフィールドやメソッドでselfを省略することはできません。また型は変数名の後ろにきます。
クラスフィールドやクラスメソッドを定義したい場合は戻り値の型の前にstaticをつけます。
戻り値の後にstaticをつけることはできないので注意してください。ちなみにprivate指定はありません。
printfのところでarrayを使っているのはClover2には可変長引数がないため
printfの第二引数にはArray&lt;Object&gt;を取るためです。とりあえず、そういうものだと思ってください。
前述のとおりStudentクラスの定義はStudent.clcなどとファイル名を付けて保存してください。そのStudentクラスを使うスクリプト本体は
Student.clなどとしてください。コンパイルは

> &gt; cclover2 Student.clc
> &gt; cclover2 Student.cl

とします。コンパイル後はStudent.clclという学生のデータ用のクラスファイルとStudent.cloという仮想マシン上で実行するための
バイナリファイルが作成されます。

実行は

> &gt; clover2 Student.clo

です。

# クラスフィールドとクラスメソッド

クラスフィールドやクラスメソッドとはクラス固有のフィールドやメソッドのことです。
インスタンスを作ってもクラスメソッドやクラスフィールドは新たには作られません。以下のように使います。

clcファイル

> class ClassA {<br>
> 　　classField: static int;<br>
> 　　def classMethod(a:int): static {<br>
> 　　　　printf("ClassA.classMethod %d\n", array { a });<br>
> 　　}<br>
> }<br>

clファイル

> ClassA.classField = 1;<br>
> printf("ClassA.classField %d\n", array { ClassA.classField });<br>
> ClassA.classMethod(2);<br>

実行結果は<br>
ClassA.classField 1<br>
ClassA.classMethod 2<br>
となります。<br>

フィールドの型前やメソッドの戻り値の型の前にstaticを指定するとクラスフィールドやクラスメソッドが作成されます。
クラスフィールドをクラス側で初期化したい場合はinitializeメソッドにstaticをつけてください。
クラスのロード時に呼ばれます。逆にクラスの削除時にはfinalizeメソッドが呼ばれます。

clcファイル

> class ClassB <br>
> {<br>
> 　　classField: static int;<br>
> <br>
> 　　def initialize():static {<br>
> 　　　　ClassB.classField = 123;<br>
> 　　}<br>
> 　　def finalize():static {<br>
> 　　　　println("ClassB is deleted");<br>
> 　　}<br>
> }<br>

clファイル

> printf("ClassB.classField %d\n", array { ClassB.classField }); <br>

出力は

> ClassB.classField 123<br>
> ClassB is deleted<br>

となります。

# ジャストインタイムコンパイル

JITを有効にする場合はconifgureに--with-jitオプションを付けてコンパイルしてください。クラスファイルのバイトコードがClover2のクラスファイルのコンパイル時にネイティブコードにコンパイルされてダイナミックライブラリが作られます。Clover2は実行時にはネイティブコードにはコンパイルしていません。その為Clover2のJITは高速です。JITというより単なるネイティブコードコンパイラという方が正しい呼び方だとは思います。速度的にはバイトコードの3倍程度の速度がでます。ただし、ダイナミックライブラリによって実行されているため$HOME/.clover2を環境変数LD_LIBRARY_PATHに含めてください。ダイナミックライブラリの検索パスに追加しないとダイナミックライブラリが検索されないためバイトコードによって実行されてしまいます。ユーザーが作ったクラスファイルを$HOME/.clover2に登録する場合、lib[クラス名].so, lib[クラス名].so.1.0.0も$HOME/.clover2にコピーしてください。ユーザーが作ったクラスもネイティブコードによって実行されます。

# 拡張ライブラリ

Clover2の拡張ライブラリの作成は結構複雑です。C言語でのソースの書き方はsrc/class_system.cを参考にすればいいと思います。注意点はオブジェクトは必ずClover2のスタック上に存在しないといけないということです。そうでないとGCでゴミオブジェクトと判定されて削除されてしまいます。GCが呼び出されるタイミングはオブジェクトを作る関数全般です。この時スペースが無ければGCが呼び出されます。難しいと思いますがsrc/class_system.cを参考に書いてください。<br>
<br>
Clover2の拡張ライブラリの作成は複雑ですが、主にC言語の関数の薄いラッパーとして実装することを想定しています。そうすれば、それほど複雑にせずに作成することが出来ます。一応Clover2のデータはC言語のデータに構造体以外は対応するものを用意しています。構造体もポインタである場合はpointer型として扱うと特に問題がないです。問題は構造体を直接使っている場合で、その場合面倒ですが、構造体の一つ一つのフィールドを引数として渡して、C言語の関数側で構造体を作成してください。そうすれば特に問題なくC言語の関数のラッパーメソッドとして定義することができます。<br>
C言語での定数はクラスフィールドとして定義してinitializeクラスメソッドで初期化してください。初期化の仕方はsrc/class_system.cやFile.clcなどが参考になるでしょう。C言語でのマクロはメソッドとして定義してしまえば特に問題がないです。<br>
<br>
後参考になるソースとしてはext.clc, ext.cl, ext/hello.cがあります。テストコードですが簡単な拡張ライブラリの書き方として参考になるかと思います。<br>
<br>
もう一つの注意点はnative methodはstaticでしか作れない点です。クラスメソッドとして定義するしかないです。native methodはC言語の関数の薄いラッパーとして定義することを想定しているためです。一度C言語のラッパーメソッドさえ用意してしまえば、あとはClover2側のクラスでそれを使って処理を書いてしまえばいいという考え方です。<br>
<br>
一応ちょっとだけ詳しく書いておきます。まずはC言語でext/hello.cを参考に関数を書いてください。そして、その関数を含むダイナミックライブラリを作ってください。ダイナミックライブラリの作り方はMakefileにダイナミックライブラリを作っているコマンドがあるはずなので、それを参考にしてください。それをnative methodを定義したいクラスのクラスメソッドinitializeのなかで、System.dlopenを使ってロードします。そしてSystem.dlsymで関数のポインタを得ます。得た関数のポインタをdef put_fun_to_hash_for_native_method(path:String, fun_name:String, native_method:pointer): static native;メソッドでClover2に登録します。put_fun_to_hash_for_native_method(path:String, fun_name:String, native_method:pointer)の引数のpathは例えばTestAクラスのfun(a:int, b:int)メソッドなら"Test.fun(int,int)"という文字列を渡します。この"Test.fun(int,int)"には空白があってはいけません。引数がない場合は"Test.fun()"などとなります。2番めの引数のfun_nameは"Teset_fun"とします。そしてC言語ではTest_funという関数を定義すると終わりです。C言語の関数をClover2のメソッドとする登録の仕方はext.clcを参考にしてください。<b
<br>
説明が下手ですみません。詳しくはext.clc, ext.cl, ext/hello.cを見て大まかな書き方を学んで、src/class_system.cでC言語の関数の書き方を学んでくださいしか言えません。申し訳ないです。<br>
<br>

# 文字列クラス

文字列はダブルクォート"で囲まれた文字を表します。

> &gt; "ABC"<br>
> ABC<br>

文字列の連結はappendを使います。

> &gt; "ABC".append("DEF")<br>
> ABCDEF<br>

Clover2の文字列は可変長です。保持している文字列のメモリは大きくすることができます。
文字列の比較はequalsを使います。

> &gt; "ABC".equals("ABC")<br>
> true<br>
> &gt; "ABC".equals("DEF")<br>
> false<br>

文字列のある場所（インデックス）の文字を得るためにはcharsを使います。

> &gt; "ABC".chars(1)<br>
> B<br>

インデックスは0が最初の数です。1は2つ目の文字となります。最近の言語ではインデックスは0から始まることが多いです。1から始まる言語は昔はあることありました。(BASIC, PASCALなど)。感覚的には変かもしれませんが、比較演算子との兼ね合いで0から始まることのほうがメリットがあります。例えば

> a:String = "ABC";<br>
> for(i:int =0; i&lt;3; i++) {<br>
> 　a.chars(i).println();<br>
> }<br>

出力
> A<br>
> B<br>
> C<br>

もし、これがインデックスが1から始まるとfor(i:int = 1; i&lt;=3; i++) {... }と書かなくてはならないため、不自然な感じがすると思います。そのため、最近の言語ではインデックスは0が最初の数と決まっていることが多いです。

インデックスの負の数は後ろから数えた文字となります。

> &gt; "ABC".chars(-1)<br>
> C<br>
> &gt; "ABC".chars(-2)<br>
> B<br>

部分文字列を得たいときはsubStringを使います。

> &gt; "ABCDEFG".subString(1,3)<br>
> BC<br>

subStringの2番目の引数のインデックスの文字は含みません。

負数を指定すると後ろから数えたインデックスとなります。

> &gt; "ABCDEFG".subString(3,-1)<br>
> DEFG<br>
> &gt; "ABCDEFG".subString(3,-2)<br>
> DEF<br>

文字列を比較するためにはcompareを使います。

> &gt; "ABC".compare("BCD");<br>
> -1<br>
> &gt; "DEF".compare("ABC");<br>
> 3<br>

引数のほうがあとに来る文字なら負数が返ります。引数のほうが前に来る文字なら正数が返ります。
まあ、僕らは日本人なので日本語をcompareすることはあまりないと思いますがアルファベットの処理を行う時には
役に立つでしょう。
負数と正数のどちらかがわからなくなる場合が多いと思いますが、こう考えればいいと思います。

> &gt; "ABC".compare("BCD") < 0<br>
> true<br>
> &gt; "BCD".compare("ABC") > 0<br>
> true<br>

オブジェクト側が引数より大きい場合は>0が真となります。オブジェクト側が引数より小さい場合は<0となります。オブジェクトと引数の順番通りに>0や<0が成り立ちます。オブジェクト側が左辺値、引数側が右辺値と考えるといいと思います。

文字列の中からある特定の文字列のインデックスを得たいときはindexOfを使います。

> &gt; "ABC".indexOf(/B/)<br>
> 1<br>

/B/は正規表現でまた正規表現クラスのところで書きます。ここでは探したい文字を指定すればいいと覚えてもらっていればいいです。
もし見つからないときは-1を返します。

> &gt; "ABC".indexOf(/D/)<br>
> -1<br>

文字列の長さを得たい場合はlengthを使います。

> &gt; "ABC".length()<br>
> 3<br>

文字列を出力したい場合はprint,println,printfを使います。

> &gt; "ABC".println();<br>
> ABC<br>
> &gt; "ABC".print();<br>
> ABC<br>
> &gt; "ABC".printf("<%s>");<br>
> &lt;ABC&gt;<br>

printlnは改行付きの出力です。printは改行はしません。printfはフォーマット文字列を使った文字列の出力で%sというのはオブジェクトの文字列を表します。この場合は文字列しか引数に取ることしかできないので、%sしか使いませんが以下のように使うことができます。

> &gt; printf("name %s age %d\n", array { "Minato Daisuke", 39 });<br>
> name Minato Daisuke age 39<br>

第二引数のarrayの第一要素が%sに第二要素が%dに書き込まれて出力されます。
%sや%dは以下のように要素の型によって使い分けます。
<br>
%c 1文字として出力する 文字型<br>
%lc 1文字として出力する。UTF32対応(日本語など)<br>
%d 10進数で出力する 整数型<br>
%x 16進数で出力する<br>
%o 8進数で出力する<br>
%f [-]dddd.ddddddの形式で出力する<br>
浮動小数点型 %e 指数形式で出力する<br>
%s 文字列として出力する 文字列。UTF32対応。Bufferクラスもこれで出力します。<br>
%ls 使わない。Stringクラスは%sで出力する。<br>
<br>
詳しくは検索エンジンでprintf フォーマットなどと検索してみてください。C言語とほとんど同じです。

<br>
文字列はプリミティブ型じゃないため、メソッドしか受け取りません。演算子の対象にすることはできません。

# 文字列への式の埋め込み

> a:int = 123;<br>
> b:String = "abc\\{a.toString()}def";<br>

のようにします。Path, Regex, Bufferへの式の埋め込みも同様です。

追記。toString()は省略できるようになりました。

> a:int = 123;<br>
> b:String = "abc\\{a}def";<br>

は上記と同等のコードです。

# 配列

配列とは添え字でアクセスできるオブジェクトやプリミティブ型の値の集合です。まとめて数値などを扱うことができます。

以下のようにつかいます。

> &gt; a:int[] = new int\[3\]\(\);<br>
> 3 length array of Integer<br>
> &gt; a[0] = 100;<br>
> 100<br>
> &gt; a[1] = 200;<br>
> 200<br>
> &gt; a[2] = 300;<br>
> 300<br>
> &gt; a[1]<br>
> 200<br>

配列を作るにはもう一つ方法があります。以下のように作ります。

> &gt; a:int[] = [ 100, 200, 300 ];<br>
> 3 length array of Integer<br>
> &gt; a[1]<br>
> 200;<br>

表示では3 length array of Integerと表示されますが、内部的にはint型の配列が作られてます。インタプリタではtoString()を内部的に呼び出しているため、Array&lt;Integer&gt;というint[]の配列のラッパークラス（包み込むためのクラス）が作られてtoString()が呼び出されているためです。プリミティブ型はメソッドコールされるとラッパークラスに自動的にboxingされます。

配列がなぜあるかですが、まとめて値を処理したい場合に便利だからです。

> &gt; a:int[] = [ 100, 200, 300 ];<br>
> 3 length array of Integer<br>
> &gt; for(i:int = 0; i&lt;3; i++) {<br>
> 　a[i] = a[i] + 100;<br>
> }<br>
> &gt; a[0];<br>
> 200<br>
> &gt; a[1];<br>
> 300<br>
> &gt; a[2];<br>
> 400<br>

上の例ではまとめて配列一つ一つの要素に+100しています。

# コンテナライブラリ

コンテナライブラリとは値を保持するクラスの集まりです。コレクションとも呼ばれます。コレクションは配列のように複数の値を一つの変数に
入れることができます。
Array, List, Hash, TupleがCloverにはあります。
Arrayは単なる配列のラッパークラスで、プリミティブ型である配列にメソッドコールができるようにするためにあるだけです。
そのため要素の追加や削除をすることができませんが、インデックスによるランダムアクセス（先頭からアクセスするのではなくて要素の真ん中や好きな場所へのアクセス）は配列と同じく最速です。
Listは長さの変えられるコレクションで、要素の追加や削除をすることができます。ただし、インデックスによるランダムアクセスは遅いです。
（先頭の要素から辿ってアクセスされます）。しかし、要素の数を増やしたり削除したりできるためコレクションでは主力となるクラスでしょう。
Hashは他の言語ではMapとも呼ばれて、keyとitemのペアで要素を保持します。keyでのitemへのアクセスは最速です。変数のある値に対応した値の要素を保持することができます。
Tupleは要素の型がそれぞれ違う場合に便利に使えます。他のコレクションライブラリでは同じ型（インターフェース）を持つものしかコレクションできません。(List&lt;Object&gt;などとすれば型の違う要素を入れることができますが)<br>

Arrayは配列のラッパークラスです。配列にメソッドコールを行うとArrayにboxingされます。

> &gt; a:int[] = [ 1, 2, 3 ]<br>
> 3 length array of Integer<br>
> &gt; a.each(lambda(n:Integer) { n.println(); });<br>
> 1<br>
> 2<br>
> 3<br>

要素もboxingされてintからIntegerとなっています。lambda式はブロックのオブジェクトです。処理を塊としてメソッドに渡すことが
できます。Arrayクラスはあまり使わないと思われるためeach以外の組み込みのメソッドは特に用意していません。

Arrayの値の表現は以下です。

> &gt; a:Array&lt;Integer&gt; = array { 1, 2, 3 }<br>
> 3 length array of Integer<br>
> &gt; a.each(lambda(n:Integer) { n.println(); });<br>
> 1<br>
> 2<br>
> 3<br>

Arrayクラスの仲間にEqualableArray, SortableArrayがあります。EqualableArrayはequalsによって配列同士を同一の値を要素が保持しているか比較することができます。

> &gt; a:EqualableArray&lt;Integer&gt; = equalable_array { 1, 2, 3 }<br>
> array { 1,2,3 }<br>
> &gt; a.equals(equalable_array { 1, 2, 3 });<br>
> true<br>
> &gt; a.equals(equalable_array { 4, 5, 6});<br>
> false<br>

要素同士の比較のため要素にはIEqualableインターフェースが持つメソッドがある必要があります。
それ以外はEqualableArrayクラスの要素となることができません。

> interface IEqualable<br> 
> {<br>
> 　　def equlas(right:Self): bool;<br>
> 　　def toString(): String;<br>
> }<br>

インターフェースとは後述もしますが、インターフェースが定義するメソッドを持つクラスはインターフェースに代入することができます。つまり、この場合EqualableArrayの要素はequalsとtoStringメソッドを持つ必要があります。Selfという型はそのクラス自身のクラスを表します。
つまり、EqualableArrayの要素になるためには以下のようにクラスを定義します。

> class EqualableArrayElementClass<br>
> {<br>
> 　　value:int;<br>
> 　　def initialize(value:int) {<br>
> 　　　　self.value = value;<br>
> 　　}<br>
> 　　def equals(right:EqualableArrayElementClass):bool {<br>
> 　　　　return self.value == right.value;<br>
> 　　}<br>
> 　　def toString(): String {<br>
> 　　　　return self.value.toString<br>
> 　　}<br>
> }<br>

このクラスはIEqualableに代入することができるので、EqualableArray&lt;EqualableArraryElementClass&gt;というコレクションを作ることができます。

SortableArrayはソートすることができます。ソートにはquick sortが行われています。

> &gt; a:SortableArray&lt;Integer&gt; = sortable_array { 4, 3, 5, 1, 2 }<br>
> array {4, 3, 5, 1, 2}<br>
> &gt; a.sort();<br>
> array {1, 2, 3, 4, 5}<br>

SortableArrayの要素になるためには

> interface ISortable<br>
> {<br>
> 　　def equals(right:Self): bool;<br>
> 　　def toString():String;<br>
> 　　def compare(item:Self): int;<br>
> }<br>

ISortableインターフェースを実装する必要があります。compareは例えばInteger型なら以下のように定義されています。

> def compare(right:Integer): int {<br>
> 　　if(self.value &lt; right.value) {<br>
> 　　　　return -1;<br>
> 　　}<br>
> 　　elif(self.value == right.value) {<br>
> 　　　　return 0;<br>
> 　　}<br>
> 　　else {<br>
> 　　　　return 1;<br>
> 　　}<br>
> }<br>

compareは要素同士を比較して左辺値が右辺値より小さいときは-1、大きいときは1、等しいときは0を返すメソッドです。このメソッドとtoString, equalsを実装するとsortable_arrayの要素となることができます。

Arrayは単なる配列のラッパークラスなので配列長さを変えたりすることはできません。(要素の追加や削除はない)
次のListクラスが可変長（サイズの変えられる）のコンテナライブラリとして使うことが多いはずです。

> &gt; a:List&lt;Integer&gt; = new List&lt;Integer&gt;();<br>
> Null list<br>
> &gt; a.add(1);<br>
> 1 length list of Integer<br>
> &gt; a.add(2);<br>
> 2 length list of Integer<br>
> &gt; a.add(3);<br>
> 3 length list of Integer<br>
> &gt; a.each(lambda(item:Integer) { item.println() });<br>
> 1<br>
> 2<br>
> 3<br>
> 3 length list of Integer<br>

addメソッドによってリストに要素を追加することができます。1や2などプリミティブ型の値を引数として渡していますがInteger型にboxingされてListに渡されています。プリミティブ型自体はListの要素になることはできません。<br>
リストの値の表現は以下のように書きます。

> &gt; a:List&lt;Integer&gt; = list { 1,2,3 }<br>
> &gt; a.each(lambda(item:Integer) { item.println() });<br>
> 1<br>
> 2<br>
> 3<br>
> 3 length list of Integer<br>

insertで間に要素を入れることができます。

> &gt; a.insert(1, 10);<br>
> 4 length list of Integer<br>
> &gt; a.each(lambda(item:Integer) { item.println() });<br>
> 1<br>
> 10<br>
> 2<br>
> 3<br>
> 4 length list of Integer<br>

insertの第一引数は負数もとることができます。-1が末尾です。

> &gt; a.insert(-1, 7);<br>
> 5 length list of Integer<br>
> &gt; a.each(lambda(item:Integer) { item.println() });<br>
> 1<br>
> 10<br>
> 2<br>
> 3<br>
> 7<br>
> 5 length list of Integer<br>

eachは先頭からですがeachReverseは末尾から先頭までブロックを実行します。

> &gt; a.eachReverse(lambda(item:Integer) { item.println() });<br>
> 7<br>
> 3<br>
> 2<br>
> 10<br>
> 1<br>
> 5 length list of Integer<br>

replaceで要素を置き換えることができます。

> &gt; a.replace(0,2);<br>
5 length list of Integer<br>
> &gt; a.each(lambda(item:Integer) { item.println() });<br>
> 2<br>
> 10<br>
> 3<br>
> 7<br>
> 5 length of Integer<br>

mapで各要素の値をブロックによって変えて新たなリストを作ることができます。

> &gt; b:List&lt;String&gt; = a.map(lambda(item:Integer):Anonymous { return item.toString(); })<br>
> 5 length of Integer<br>
> &gt; b.each(lambda(item:String) { item.println(); });<br>
> 2<br>
> 10<br>
> 2<br>
> 3<br>
> 7<br>
> 5 length list of String<br>

Anonymousクラスはどんな型のクラスも代入することができるクラスです。型チェックをしません。この場合item.toString()で文字列型が返されてますが、lambdaの戻り値の型はAnonymousなので型チェックせずにコンパイルが通ります。mapによってすべての要素が文字列になり、b:List&lt;String&gt;に代入されています。

(2017/10/31に追記)<br>
ーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーー<br>
後からの変更ですがmapの定義が変わったので、型チェックが行えるようなりました。以下はコンパイルが通ります。

> a:List&lt;String&gt; = list { 1, 2, 3 }.map() {|n:Integer| reutrn n.toString() }<br>

まあ、これが通って当たり前ですね。KotlinのList.mpaの定義を参考にしてます。内部的にはmethod genericsが使われています。詳しくはContainer.clcのList.mapの定義を見てください。<br>
ーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーー<br>

selectは各要素である条件を満たすものを選んで新たなリストを作ります。

> &gt; c:List&lt;Integer&gt; = a.select(lambda(item:Integer):bool { return item > 5; });<br>
> 2 length list of Integer<br>
> &gt; c.each(lambda(item:Integer) { item.println(); });<br>
> 10<br>
> 7<br>
> 2 length list of Integer<br>

この場合は5より大きな数値が選ばれています。itemはInteger型ですが演算子>の対象になるとunboxingされてint型となるので演算子の対象にすることができます。

subListは部分リストを作ります。

> &gt; a.subList(1,3).each(lambda(item:Integer) { item.println(); });<br>
> 10<br>
> 2<br>
> 2 length list of Integer<br>

第二引数のインデックス自身は含みません。

reverseはリストを反転します。

> &gt; a.reverse().each(lambda(item:Integer) { item.println(); });<br>
> 7<br>
> 3<br>
> 2<br>
> 10<br>
> 2<br>
> 5 length list of Integer<br>

リストにはArrayと同じくEqualableListとSortableListがあります。EqualableListはIEqualableインターフェースを実装していれば、要素にすることができます。SortableListはISortableです。

EqualableListはリスト同士を比較して等しいか等しくないかを判定することができます。

> &gt; a:EqualableList&lt;Integer&gt; = equalable_list { 1,2,3 };<br>
> list {1,2,3}<br>
> &gt; a.equals(equalable_list { 1, 2, 3});<br>
> true<br>

SortableListはソートすることができます。マージソートしています。

> &gt; a:SortableList&lt;Integer&gt; = sortable_list { 4,5,1,3,2 };<br>
> list {4,5,1,3,2}<br>
> &gt; a.sort();<br>
> list {1,2,3,4,5}<br>

次はHashにいきたいと思います。Hashは他の言語ではMapとも呼ばれて、キーとして使う、あるオブジェクトに対応した、アイテムとなるオブジェクトに素早くアクセスすることがでます。以下の例を見たほうが早いでしょう。

> &gt; a:Hash&lt;String, Integer&gt; = new Hash&lt;String, Integer&gt;();<br>
> hash {}<br>
> &gt; a.put("Daisuke", 38);<br>
> hash {Daisuke:38}<br>
> &gt; a.put("Yuka", 38);<br>
> hash {Daisuke:38,Yuka:38}<br>
> &gt; a.get("Daisuke")<br>
> 38<br>
> &gt; a.get("Yuka");<br>
> 38<br>

putでキーとアイテムをペアでaに入れています。第一引数がキーで第二引数がアイテムです。getによってキーからアイテムを得ています。
逆にアイテムからキーを得る場合はgetKeyを使います。

> &gt; a.getKey(38)<br>
> Daisuke<br>

DaisukeもYukaもアイテムの値が同じなのでDaisukeかYukaかどちらかが得られます。
値の表現は以下です。

> &gt; b:Hash&lt;String, Integer&gt; = hash { "Daisuke":38, "Yuka":38 };<br>
> hash {Yuka:38,Daisuke:38}<br>
> &gt; b.get("Daisuke");<br>
> 38<br>

ハッシュには入れた順番と格納されている順番は無関係です。全部の要素にアクセスするeachは格納されている順番とは全然関係なくアクセスされます。

> &gt; a.each(lambda(key:String, item:Integer) { printf("name %s age %d\n", array { key, item }); }<br>
> name Yuka age 38<br>
> name Daisuke age 38<br>
> hash {Yuka:38,Daisuke:38}<br>

これを防ぐにはListと組み合わせて順番を格納するクラスを作るしかないです。CloverはListもHashもC言語で書かれていなくてClover自身で記述されているので、そのようなクラスをユーザーが作ることも可能です。もしくはCloverはopen classなのでHashにListを格納して、そのようなクラスを作ることも可能でしょう。<br>

Hashにも実装されていないといけないインターフェースがあります。
HashのGenericsの第一引数のクラスのインターフェースはIHashKeyで以下のメソッドが実装されている必要があります。

> integerface IHashKey<br>
> {<br>
> 　　def getHashKey(): uint;<br>
> 　　def equals(right:Self): bool;<br>
> 　　def toString(): String;<br>
> }<br>

equalsやtoStringはISortableでも出てきたので説明は不要だと思うのでgetHashKeyの説明をしたいと思います。getHashKeyとはキーとなるオブジェクト固有の数値を返すものです。ハッシュ値と呼ばれます。例えばStringクラスなら以下のように定義されています。

> def getHashKey(): uint {<br>
> 　　key:uint = 0;<br>
> 　　for(i:int = 0; i&lt;self.len; i++) {<br>
> 　　　　key += self.buffer[i].to_uint;<br>
> 　　}<br>
><br>
> 　　return key;<br>
> }<br>

これは簡単に言うとStringのすべての文字をto_uintによって数値に変換して合計したものを返しています。to_uintは型変換用のスペシャルフィールドでプリミティブ型にはメソッドがありませんが、型変換用にスペシャルフィールドはあります。メソッドのようなものです。ハッシュ値は衝突しても（同じ値を返しても）特に問題はありませんが、衝突するとハッシュの値にアクセスするgetなどが少し遅くなります。できるだけ固有の値を返してください。<br>

HashのGenericsの第二引数はIEqualableで前述したとおりにequalsとtoStringメソッドがあればOKです。<br>

Hashには以下のようなメソッドもあります。

> &gt; a := hash { "Daisuke":38, "Yuka":38, "Kuniko":34, "Tomoaki":35 };<br>
> hash {Tomoaki:35,Yuka:38,Daisuke:38,Kuniko:34}<br>
> &gt; a.length();<br>
> 4<br>

length()はハッシュのキーとアイテムのペアの数を返します。
a := hashという記述はCloverは変数の宣言時に型名は省略できるのでこのように記述できます。

> &gt; a.equals(hash {"Daisuke":38});<br>
> false<br>
> &gt; a.equals(hash {"Tomoaki":35, "Daisuke":38, "Kuniko":34, "Yuka":38 });<br>
> true<br>

equalsは格納されているアイテムとキーが一致すればtrueを返します。ハッシュは順不同なので順番は関係がありません。<br>

次にTupleに移りたいと思います。Tupleも例を見ていただいたほうが早いでしょう。

> &gt; a:Tuple3&lt;String, Integer, String&gt; = tuple { "Daisuke", 38, "Kameoka" }<br> 
> tuple {Daisuke,38,Kameoka}<br>
> &gt; a.value1<br>
> Daisuke<br>
> &gt; a.value2<br>
> 38<br>
> &gt; a.value3<br>
> Kameoka<br>

Tupleのクラス名はGenericsの引数の数を明示しないといけません。例えば引数が1個ならTuple1, 2個ならTuple2, 3個ならTuple3です。一つ目の値にアクセスするためにはvalue1というフィールドにアクセスしてください。２つ目はvalue2です。<br>

以下のメソッドがあります。

> &gt; a := tuple { "Daisuke", 38, "Kameoka" };<br>
> tuple {Daisuke,38,kameoka}<br>
> &gt; a.equals{tuple {"Daisuke", 38, "Kyoto" };<br>
> false<br>
> &gt; a.equals{tuple {"Daisuke", 38, "Kameoka" };<br>
> true<br>

equalsで値が同一か比較することができます。TupleのGenericsで実装しておかないといけないインターフェースはIEqualableです。equlasとtoStringが実装されている必要があります。

> interface IEqualable<br> 
> {<br>
> 　　def equlas(right:Self): bool;<br>
> 　　def toString(): String;<br>
> }<br>

以上でコレクションは終わりです。

後からの追加ですがsortable_list{1,2,3}はslist{1,2,3}, equalable_list{1,2,3}はelist{1,2,3},sortalbe_array{1,2,3}はsarray{1,2,3}, equalable_array{1,2,3}はearray{1,2,3}と省略して宣言することができます。

# boxingとunboxing

前述したとおり型にはプリミティブ型とそうでないユーザークラス型の2種類あります。プリミティブ型はGenericsの型引数になるときはboxingされます。以下のように変換されます。

> int → Integer<br>
> uint → UInteger<br>
> byte → Byte<br>
> ubyte → UByte<br>
> short → Short<br>
> ushort → UShort<br>
> long → Long<br>
> ulong -> ULong<br>
> char → Char<br>
> float → Float<br>
> double → Double<br>
> bool → Bool<br>
> pointer → Pointer<br>

またメソッドコールされるときもboxingされます。わかりやすく言うとプリミティブ型には演算子しかありません。またユーザークラスにはメソッドコールしかありません。プリミティブ型にメソッドコールされるときは対応するユーザークラスにboxingされるということです。
また逆にユーザークラスを演算子の対象にするとunboxingされて対応するプリミティブ型になるということです。

# プリミティブ型とスペシャルフィールド

プリミティブ型にメソッドコールはありませんがスペシャルフィールドはあります。フィールドなのでメソッドコールのように()はいりません。例えば

> 1.to_long<br>
> 1.1.to_int<br>
> true.to_int<br>

などと書きます。

プリミティブ型には以下のものがあります

> toString 文字列クラスにキャストする<br>
> toByte Byteクラスにキャストする<br>
> toUByte UByteクラスにキャストする<br>
> toShort Shortクラスにキャストする<br>
> toUShort UShortクラスにキャストする<br>
> toInteger Integerクラスにキャストする<br>
> toUInteger UIntegerクラスにキャストする<br>
> toLong Longクラスにキャストする<br>
> toULong ULongクラスにキャストする<br>
> toFloat Floatクラスにキャストする<br>
> toDouble Doubleクラスにキャストする<br>
> toPointer Pointerクラスにキャストする<br>
> toChar Charクラスにキャストする<br>
> toBool Boolクラスにキャストする<br>
> to_byte byte型にキャストする<br>
> to_ubyte ubyte型にキャストする<br>
> to_short short型にキャストする<br>
> to_ushort ushort型にキャストする<br>
> to_int int型にキャストする<br>
> to_uint uint型にキャストする<br>
> to_long long型にキャストする<br>
> to_ulong ulong型にキャストする<br>
> to_float float型にキャストする<br>
> to_double double型にキャストする<br>
> to_char char型にキャストする<br>
> to_pointer pointer型にキャストする<br>
> to_bool bool型にキャストする<br>

charクラスには以下のものがあります

> to_upper アルファベットを小文字に変換します<br>
> to_lower アルファベットを大文字に変換します<br>

配列には以下のものがあります。

> length 配列の大きさを得る。<br>
> toArray Arrayクラスにキャストされます。<br>

正規表現クラスには以下のものがあります。

> global グローバルフラグがあるかboolで返します<br>
> ignoreCase 検索時の大文字小文字を無視するフラグをboolで返します<br>
> multiline 検索時のマルチラインフラグをboolで返します<br>
> extended 拡張正規表現を使っているかboolで返します<br>
> dotAll dotAllフラグをboolで返します<br>
> anchored anchordフラグをboolで返します<br>
> dollarEndOnly dollarEndOnlyフラグをboolで返します<br>
> ungreedy ungreedyフラグをboolで返します。<br>

# スペシャルメソッド

ユーザークラスには必ず持っているメソッドがあります。

> identifyWith(object:Object): bool<br>

変数が保持しているオブジェクトが同じかどうか判定します。

> &gt; a:Integer = new Integer(5);<br>
> 5<br>
> &gt; b:Integer = a;<br>
> 5<br>
> &gt; b.identifyWith(a)<br>
> true<br>
> &gt; c := new Integer(6);<br>
> 6<br>
> &gt; b.identifyWith(c)<br>
> false<br>

nullを保持しているかどうかの判定にも使えます。

> &gt; a:Integer = null;<br>
Null pointer eception(3)<br>
compile or runtime error<br>
> &gt; a.identifyWith(null)<br>
> true<br>

インタプリタではtoString().chomp().println()されているためエラーが出ています。あまり気にしないでください。

次にオブジェクトのクラス名を得るclassNameがあります。

> className():String<br>

> &gt; a := new Integer(5);<br>
> 5<br>
> &gt; a.className();<br>
> Integer<br>

Anonymous型に変換するtoAnonymous()があります。

> toAnonymous():Anonymous<br>

> &gt; a := new Integer(5);<br>
> 5<br>
> &gt; b:String = a.toAnonymous()<br>
> field index is invalid<br>
> compile or runtime error<br>
> &gt; c:Integer = a.toAnonymous()<br>
> 5<br>

Anonymous型に変換するとどんな型の変数にも代入できます。型チェックを完全に無視することができます。
上の例ではaがInteger型でString型のbに代入していますがコンパイルエラーにならずにコンパイルは通ってます。
たまたまランタイム時にエラーが検出できてエラーとなっていますが、偶然です。
toAnonymous()はユーザーの責任でエラーがないかチェックしないといけません。

> toNull(): Null<br>

nullに変換します。インタプリタで戻り値の表示を抑制したい場合に使ってください。

> ID(): int<br>

オブジェクトの固有のIDを返します。デバッグ用で特にユーザーでは使うことはないでしょう。

# インターフェース

インターフェースとは実装しなければならないメソッドを定義して、そのメソッドがある複数のクラスを統一的に扱おうというものです。
具体的には

> interface IMyIntereface<br>
> {<br>
> 　　def getValue(): int<br>
> 　　def show()<br>
> }<br>

のように定義します。インタフェース名には慣習的にIを最初につけることが多いです。このIMyInterfaceというインタフェースにはint型の値を得るgetValue()というメソッドとshow()という値を表示するためのメソッドを定義する必要があることを定義しています。
例えば

> class MyClasssA<br>
> {<br>
> 　　def initialize() {<br>
> 　　}<br>
> 　　def getValue():int {<br>
> 　　　　return 123;<br>
> 　　}<br>
> 　　def show() {<br>
> 　　　　println("123");<br>
> 　　}<br>
> }<br>

> class MyClasssB<br>
> {<br>
> 　　def initialize() {<br>
> 　　}<br>
> 　　def getValue():int {<br>
> 　　　　return 345;<br>
> 　　}<br>
> 　　def show() {<br>
> 　　　　println("345");<br>
> 　　}<br>
> }<br>

というクラスを定義すると

> a:IMyInterface = new MyClassA();<br>

や

> b:IMyInterface = new MyClassB();<br>

のようにIMyInterfaceという変数にgetValue()やshow()が定義されているためMyClassAやMyClassBが代入することができます。
代入したインターフェースには定義されているメソッドを呼び出すことができ、入っているMyClassAかMyClassBのメソッドを呼び出すことができます。

> &gt; a.show();<br>
> 123<br>
> &gt; b.show();<br>
> 345<br>

どのようなときに便利かというとメソッドの引数にインターフェースを使う場合などです。例えば

> class MyClassC<br>
> {<br>
> 　　def initialize() {<br>
> 　　}<br>
> 　　def show(my_interface:IMyInterface) {<br>
> 　　　　my_interface.show();<br>
> 　　}<br>
> }<br>

などです。MyClassCのshowメソッドの引数にはClassAもClassBのオブジェクトも渡すことができます。

> &gt; a:MyClassA = new MyClassA();<br>
> &gt; b:MyClassB = new MyClassB();<br>
> &gt; c:MyClassC = new MyClassC()<br>
> &gt; c.show(a);<br>
> 123<br>
> &gt; c.show(b);<br>
> 345<br>

このように変数に代入されたオブジェクトによって呼ばれるメソッドが変わることをポリモフィズムといいます。IMyInterfaceのメソッドを実装していれば、どのようなクラスもMyClassCのshowに渡すことができ、便利なのです。

インターフェースの実装時、実装しているクラス自身を表したいときがあります。そのときはSelfというクラス名を使ってください。

> interface MyInterface2<br> 
> {<br>
> 　　def equals(right:Self):bool;<br>
> }<br>

このインターフェスは以下の様に実装します。

> class MyClassA<br>
> {<br>
> 　　value:int;<br>
> 　　def initialize(value:int) {<br>
> 　　　　self.value = value;<br>
> 　　}<br>
> 　　def equals(right:MyClassA):bool {<br>
> 　　　　return self.value == right.value;<br>
> 　　}<br>
> }<br>

Selfの部分はその定義しているクラス自身のクラス名を使うとMyInterface2を実装したことになります。

# オブジェクトクラス

Objectクラスは空のインターフェースです。そのため、どのオブジェクトも代入することができます。ただし、呼び出せるメソッドはスペシャルメソッドのみとなります。className(), identfyWith()などはスペシャルメソッドのため使うことができます。className()で実行時のオブジェクトのクラスに応じた処理をしてください。何らかのクラスに変換したい場合は後述するtoAnonymous()を使ってください。

> a:List&lt;Object&gt; = new List&lt;Object&gt;();<br>
> a.add(1);<br>
> a.add("ABC");<br>
> a.each(lambda(item:Object) {<br>
> 　　if(item.className().equals("Integer") {<br>
> 　　　　item2:Integer = item.toAnonymous();<br>
> 　　　　# Integerの処理<br>
> 　　}<br>
> 　　elif(item.className().equals("String") {<br>
> 　　　　item2:String = item.toAnonymous();<br>
> 　　　　# Stringの処理<br>
> 　　}<br>
> });<br>

# 移譲

移譲は継承のないClover2にとっては継承の代わりになる機能です。以下のように使います。

> class ClassB <br>
> {<br>
> 　　def initialize() {}<br>
> 　　def show() {<br>
>  　　println("HELLO delegate");<br>
> 　　}<br>
> 　　def get():int {<br>
>　　　　　　return 123;<br>
> 　　}<br>
> }<br>

> class ClassA<br>
> {<br>
> 　　　　b:delegate ClassB;<br>
>　　  def initialize() { self.b = new ClassB() }<br>
> }<br>

> a := new ClassA();<br>
> a.show();<br>
> Clover.test("delegation test", a.get() == 123);<br>

このような感じです。delegate指定をしたフィールドのクラスのメソッドはそのフィールドを含むクラスのメソッドとして定義されます。def getやdef showはClassAに定義されているのでdef getやdef showを含むインターフェースにも代入することができます。delegate指定のあるフィールドは複数持つことができます。もしメソッドが衝突したら後にdelegate指定したフィールドのメソッドが優先されます。もしメソッドが衝突した場合は自分で同名のメソッドを作り、好きなフィールドを呼ぶこともできます。Clover2は後から定義したメソッドが優先されるので。delegateをしたフィールドのメソッドの動きを変えたいときも同名のメソッドを後ろの方に定義すれば、そちらが優先されます。継承で言うoverwriteみたいなもんです。<br>
<br>
内部的にdelegate指定した場所で上の例で言うとClassAに以下のようなメソッドが定義されています。<br>
<br>
> def get() {<br>
> 　　　　　　return self.b.get();<br>
> }<br>
> def show() {<br>
> 　　　　　self.b.show();<br>
> }<br>

単純な仕組みです。delegateによって実装も共有できますしインターフェースの要件も満たすようなクラスをフィールドの含むことによって継承と同じような働きが期待できます。移譲は継承より上の概念だと思います。ぜひ、使いこなしてください。

# モジュール

Clover2には継承がないのでクラス間で実装を共有したい場合モジュールを使います。モジュールは単なるテキストでclassの定義の中でincludeされると、そのテキストがコピーされて、実装されたメソッドやフィールドが使えるようになります。

> module MModuleA<br>
> {<br>
> 　　field: int;<br>
> 　　def getFeild():int<br>
> 　　　　return self.field;<br>
> 　　}<br>
> }<br>

> class ClassA<br>
> {<br>
> 　　include MModuleA<br>
> 　　def initialize(num:int) {<br>
> 　　　　self.field = num;<br>
> 　　}<br>
> }<br>

> class ClassB<br>
> {<br>
> 　　include MModuleA<br>
> 　　def initialize(num:int) {<br>
> 　　　　self.field = num * 2;<br>
> 　　}<br>
> }<br>

MModuleAをincludeしているのでClassAやClassBではfieldフィールドやgetFieldメソッドが使えるようになります。
モジュールとインタフェースを組み合わせると継承したかのように２つ以上のクラスを同じものとして扱うことができます。この場合、例えば

> interface IInterfaceA<br>
> {<br>
> 　　def getField():int<br>
> }<br>

というインターフェースを実装するとIInterfaceAという型を持つ変数を作った場合、その中にClassAやClassBを代入することができます。

> a:IInterfaceA[] = new IInterface[2];<br>
> a[0] = new ClassA(123);<br>
> a[1] = new ClassB(123);<br>
> for(i:=0; i<2; i++) {<br>
> 　　a[i].getField().toString().println();<br>
> }<br>

このようにインタフェースとモジュールを組み合わせると継承したかのようにポリモフィズムが起こります。ポリモフィズムとはオブジェクト指向用語である違うクラスが代入された変数にあるメソッドを実行した場合代入されているオブジェクトに応じたメソッドが呼ばれる仕組みを言います。

もし、モジュールの中でincludeしたクラス自身のクラス名を使いたいときはSELFというクラス名を使います。

> module MEquals<br>
> {<br>
> 　　def equals(right:SELF):bool {<br>
> 　　　　return self.value == right.value;<br>
> 　　}<br>
> }<br>

> class ClassA<br>
> {<br>
> 　　value:int;<br>
> 　　def initialize(value:int) {<br>
> 　　　　self.value = value;<br>
> 　　}<br>
> 　　include MEquals<br>
> }<br>

> class ClassB<br>
> {<br>
> 　　value:float;<br>
> 　　def initialize(value:float) {<br>
> 　　　　self.value = value;<br>
> 　　}<br>
> 　　include MEquals<br>
> }<br>

ClassAではdef equals(right:ClassA):boolが実装されてClassBではdef equals(right:ClassB):boolが実装されます。MEqualsモジュールのSELFの部分はClassAでincludeされたときはClassAにClassBでincludeされたときはClassBに変化するためです。<br>
モジュールの中では型チェックなどは行われません。単にテキストが張り付けられてコンパイルされるだけです。その時エラーになることはあります。

# ジェネリクス

Clover2のGenericsは主にコレクションを実現するために用意されています。そのため他の言語のGenericsほど、高機能ではありません。定義は以下の様にします。

> class MyArray&lt;T:ISortable&gt;<br>
> {<br>
> 　　items:T[];<br>
> 　　def initialize() {<br>
> 　　　　self.items = null;<br>
> 　　}<br>
> 　　def add(item:T) {<br>
> 　　　　# ....<br>
> 　　}<br>
> }<br>

クラス名の後に&lt;T:ISortable&gt;とつけていますが、Tがクラス引数です。ISortableは実装していないといけないインターフェースです。使う時は

> a:MyArray&lt;Integer&gt; = new MyArray&lt;Integer&gt;();<br>

などとしてMyArrayにIntegerクラス引数を渡します。IntegerはISortableを実装しているのでコンパイルエラーになりません。クラス引数がISortableを実装していない場合はエラーとなります。TはISortableを実装しているためメソッドの定義の中ではTはISortableとして扱われ、ISortableが実装しているメソッドは呼び出すことができます。<br>

Javaと同じでnew T()はできません。Tはインターフェースなので、newできないためです。new T\[\]\(\)もできません。

# メソッドジェネリクス

> def <T:Object, R:AnInterface> method(a:T, b:R):List&lt;T&gt; {<br>
> }<br>

のように定義します。戻り値の型は引数の型によって変化します。

# アノニマウスクラス

Anonymous型はどのクラスの変数にも代入できる型です。逆にAnonymousクラスの変数にはどのクラスの値も代入することができます。ただし、実行結果はユーザー任せです。もしIntegerオブジェクトを代入したのにStringオブジェクトとして使ってしまうとシステムが落ちます。実行時のオブジェクトのクラス名はclassName()スペシャルメソッドで確認することができるので、それを使ってクラスに応じた処理を行ってください。<br>
<br>
Anonymousクラスに対するメソッドコールはインターフェースと同じく動的に処理されます。しかし、インターフェースとは違いコンパイル時には型チェックが行われず、どのようなメソッドも呼び出すことができます。もし、実行時にメソッドが見つからなかった場合実行時にMethod not found例外が起きます。Anonymousクラスへのメソッドコールの戻り値は常にAnonymousです。たとえ呼ばれたメソッドの戻り値がboolだとしてもAnonymousが戻り値としてコンパイル時に処理されます。もし他の型へ変換したくなったときはcastスペシャルメソッドを呼んでください。<br>
<br>
> a:Anonymous = new Integer(3);<br>
> a.getValue().cast("int") == 3;<br>
<br>
このようにします。Integerクラスには格納されたint型の数値を受け取るgetValue()というメソッドがありますが、Anonymous型へのメソッドコールは全てAnonymous型が戻り値となるため、毎回castする必要があります。castスペシャルメソッドはAnonymous型にのみ呼び出すことができます。<br>
<br>
プリミティブ型を除く全てのユーザークラスにはtoAnonymous()というAnonymous型に変換するスペシャルメソッドがあります。Genericsを使っているときに、実行時に問題がない場合でもコンパイル時の型チェックの問題で実装できない処理もtoAnonymousを使って実現することが可能です。<br>

# グローバルクラス

printfやprint, printlnなどが所属します。Globalクラスのクラスメソッドはクラス名を省略して呼び出すことができます。

# dynamic_class

dynamic_classのオブジェクトにはどのようなメソッド名や引数のメソッドも呼び出すことができます。呼び出されたメソッドは実行時にcallingMethodというメソッドが呼ばれて、その中で具体的な処理を行うことができます。例えば

> dynamic_class MyDynamicClass<br> 
> {<br>
> 　　def initialize() {<br>
> 　　}<br>
> 　　def callingMethod(method_name:String, params:Array&lt;Object&gt;, num_method_chains:int, max_method_chains:int) {<br>
> 　　　　if(method_name.equals("hoge") {<br>
> 　　　　　　println("hoge");<br>
> 　　　　}<br>
> 　　　　elif(method_name.equals("hogehoge") {<br>
> 　　　　　　println("hogehoge");<br>
> 　　　　}<br>
> 　　}<br>
> 　　def callingMethod(method_name:String, params:Array&lt;Object&gt;, num_method_chains:int, max_method_chains:int):static {<br>
> 　　　　if(method_name.equals("hoge") {<br>
> 　　　　　　println("class method hoge");<br>
> 　　　　}<br>
> 　　　　elif(method_name.equals("hogehoge") {<br>
> 　　　　　　println("class method hogehoge");<br>
> 　　　　}<br>
> 　　}<br>
> }<br>

のように定義します。呼び出し側は

> &gt; a:MyDynamicClass = new MyDynamicClass();<br>
> &gt; a.hoge();<br>
> hoge<br>
> &gt; a.hogehoge();<br>
> hogehoge<br>
> &gt; MyDnamicClass.hoge()<br>
> class method hoge<br>

などとします。paramsには引数のオブジェクトが配列で入ってます。Object型なので引数のオブジェクトのクラスに応じて処理を行いたい場合はclassName()メソッドを使って処理してください。num_method_chainsにはメソッドチェインで何番目かの情報がmax_method_chainsにはメソッドチェインの数がいくつ続いたかの情報が入ってます。ただ通常は使うことはないでしょう。

# コマンドクラス

Commandクラスでは外部コマンドを実行することができます。

> &gt; Command.pwd()<br>
> /home/ab25cq<br>

Commandクラスはクラスメソッドを呼ぶ場合Command.を省略することができます。

> &gt; pwd()<br>
> /home/ab25cq<br>

Commandクラスの外部コマンドの戻り値はCommandなのでメソッドチェインでシェルでいうパイプのように外部コマンドをつなげることができます。

> &gt; ls("src/").grep("main")<br>
> main.c<br>

Commandクラスのメソッドの引数には文字列以外にArray, EqualableArray, SortableArray, List, EqualableList, SortableListを渡すことができます。その場合要素が文字列の場合展開されて実行されます。

> &gt; egrep("main", p"src/".glob("\*.c"))<br>
> src/compiler.c:int main(int argc, char** argv)<br>
> src/interpreter.c:int main(int argc, char** argv)<br>
> src/main.c:int main(int argc, char** argv)<br>

p"src/".glob("\*.c")の戻り値はSortableList&lt;String&gt;ですが、要素であるStringがそれぞれegrepの引数として渡されています。<br>

toString()メソッドで出力されたテキストを文字列に変換できるのでStringのメソッドをCommandの実行結果に使うこともできます。

> &gt; ls("src/").grep("main").toString().scan(/./).join("+")<br>
> m+a+i+n+.+c<br>

toBool()メソッドで外部コマンドの実行結果が正しく終わったかどうかbool値で知ることができます。

> &gt; pwd().toBool()<br>
> true<br>

toBoolAndOutput()メソッドで出力を画面に表示しながら実行結果を得ることができます。（端末制御はされませんが、、、、）

> &gt; pwd().toBoolAndOutput()<br>
> /home/ab25cq<br>
> true<br>

write(path:STring, permission:mode_t):Commandとwrite(path:String): Commandメソッドで出力をファイルに保存することができます。

> &gt; pwd().write("output_of_pwd")<br>
> /home/ab25cq<br>
> &gt; cat("output_of_pwd")<br>
> /home/ab25cq<br>

StringクラスにはtoCommand()メソッドがありCommandクラスに変換することができるので例えばStringオブジェクトをlessしたりすることもできます。

> &gt; "ABC".scan(/./).join("+").toCommand().less()<br>
> A+B+C<br>

Commandクラスは組み込みのクラスではなくユーザークラスです。定義はCommand.clcを見てください。dynamic_classの仕組みを使って実現されています。Clover2はopen classなので、あとからメソッドを追加することも可能です。

Commandクラスのメソッドが一つの場合シェルのような記述ができます。

> &gt; ls -al src/main.c<br>
> -rw-rw-r--. 1 ab25cq ab25cq 1098  9月 18 08:01 src/main.c<br>
> &gt; vim src/main.c<br>

パイプでつなげる記述はありません。パイプのようなことがしたい場合はls("-al", "src/main.c").less()などと通常のClover2の文法通り記述してください。

# オープンクラスとincludeとmixin-layersスタイルコーディング

Clover2はオープンクラスなのでクラスの定義後フィールドやメソッドを追加することができます。やり方は単に元のクラスが定義されたソースファイルをincludeして、クラスを定義するだけです。

> &gt; vim("a.cl");<br>
> class ClassA<br>
> {<br>
> 　　field1:int;<br>
> 　　def initialize(value1:int) {<br>
> 　　　　self.field1 = value1;<br>
> 　　}<br>
> 　　def setField1(value:int) {<br>
> 　　　　self.field1 = value;<br>
> 　　}<br>
> }<br>
> &gt; vim("b.cl");<br>
> include "a.cl"<br>
> class ClassA<br>
> {<br>
> 　　field2:String;<br>
> 　　def initialize(value1:int, value2:String) {<br>
> 　　　　self.field1 = value1;<br>
> 　　　　self.field2 = value2;<br>
> 　　}<br>
> 　　def setField2(value:String) {<br>
> 　　　　self.field2 = value;<br>
> 　　}<br>
> }<br>

これでClassAにはフィールドがfield1とfield2がありメソッドはsetField1とsetField2があるようになります。コンパイルはこの場合はb.clだけで大丈夫です。もし、a.clにb.clで定義されていないクラスがある場合はa.clのコンパイルも必要です。同名のメソッドがある場合後ろに定義されたメソッドが優先されます。その時、inherit(...)でひとつ前の定義のメソッドを呼び出すことができます。うまく使うとmixin-layersというレイヤーを重ねるようにコーディングするスタイルでプログラムが書けます。

> &gt; vim("c.cl")<br>
> class ClassB<br>
> {<br>
> 　　field1:int;<br>
> 　　def initialize(value1:int) { <br>
> 　　　　self.field1 = value1;<br>
> 　　}<br>
> 　　def show() {<br>
> 　　　　self.field1.toString().println();<br>
> 　　}<br>
> }<br>
> &gt; vim("d.cl")<br>
> include "c.cl"<br>
> class ClassB<br>
> {<br>
> 　　field2:String;<br>
> 　　def initialize(value1:int, value2:String) {<br>
> 　　　　self.field1 = value1;<br>
> 　　　　self.field2 = value2;<br>
> 　　}<br>
> 　　def show() {<br>
> 　　　　inherit();<br>
> 　　　　self.field2.println();<br>
> 　　}<br>
> }<br>

d.clでフィールドが追加されてメソッドが上書きされています。上書きされたshowはメソッドコールのメソッド検索時にd.clのものが優先されます。showの中でinherit();が呼ばれているため、元のc.clのshow()が呼び出されてフィールドは両方のものが表示されます。上書されるメソッドに引数がある場合はinheritに引数をつけてください。<br>

組み込みクラスのStringやHashなどにメソッドやフィールドを追加したい場合はClover2のソースファイルに含まれる。MyOwnLibrary.clcをincludeしてください。このMyOwnLibrary.clcにはFundamental.clc→Container.clc→String.clc→File.clc→Command.clc→MyOwnLibrary.clcの順でレイヤーが重ねられているため、これらのソースファイルも必要です。
一つ注意点はこの場合コンパイル時に-coreというオプションが必要になることです。
例えば、StringやHashを機能拡張したソースファイルの名前がMyOwnLibrary2.clcだとすると

> &gt; cclover2 -core MyOwnLibrary2.clc

とコンパイルします。作られたオリジナルのString.clclなりArray.clclは$HOME/.clover2にコピーしてください。カレントディレクトリに関係なく、そのStringやArrayを使えるようになります。

# pointerクラス

pointerクラスはプリミティブ型でアドレスを扱います。ただし不正なアドレスもアクセスできるため、扱いには注意が必要です。型チェックも行われません。以下の様に使います。

> &gt; a:int = 123;<br>
> 123<br>
> &gt; b:pointer = &a;<br>
> 0x124a778<br>
> &gt; b-&gt;int = 245;<br>
> 245<br>
> &gt; a<br>
> 245<br>

&aでaのアドレスを得てbにそのアドレスを代入してます。b-&gt;intでアドレスbをint型として扱い245を代入しています。そうするとa自身も245が代入された状態になります。メソッドの引数に使えば、メソッドの戻り値としても使えるでしょう。その場合は

> def method(b:pointer@int)<br>

の様にpointerの後に@をつけて型名をつけてください。bにはintのアドレスを渡してほしいと明示するためです。@以下はアノテーションといい単なるコメントですがpointer型にはどんなアドレスも代入できてしまうためアノテーションで型名を明示しておいたほうが良いです。<br>

pointerクラスには加算と減算が使えます。例えばb++とすると

> &gt; b++;<br>
> 0x124a778<br>
> &gt; b<br>
> 0x124a779<br>

となります。加算と減算はバイト単位で++で1バイトのアドレスが増えます。--で1バイトのアドレスが減ります。

> &gt; b += 4ul;<br>
> 0x124a77d<br>

+= 4ulでbのアドレスに4バイトが加算されています。ポインタの演算の右辺値にはulong型を使います。64bitのPCの場合アドレスは64bitであるulong型のためです。アドレスは不正防止のため、毎回値が違います。昔はアドレスが固定で毎回同じだったため不正なハックの温床であったためです。MS-DOSがデファクトスタンダードだったころは他のプログラム（プロセス）のアドレスにさえアクセスできたため、いくらでも他のプログラムに悪いことができました。まあ、あの頃はパソコンは一部の人の遊びみたいなもんで、今ほどセキュリティにうるさくなかったためです。インターネットが始まりクレジットカード絡みで不正に他人のお金を使ったりできるようになったため、セキュリティも大事になりました。最近はプロセス単位でアドレスは独立しており、他のプログラムのアドレスにはアクセスできない上に、毎回アドレスの値も違うため、不正なプログラムは作りにくくなっています。

# lambdaクラス

lambdaとはコードの塊をオブジェクトして扱えるようにしたものです。関数型プログラミング言語ではおなじみの機能です。lambdaにはclosureというものもあり、lambdaは親の変数にアクセスできませんがclosureは親の変数にもアクセスできます。例を見たほうが早いと思います。

> &gt; a:lambda(int) = lambda(num:int) {<br>
> 　　for(i:=0; i&lt;num; i++) {<br>
> 　　　　println("HO!");<br>
> 　　}<br>
> }<br>
> &gt; a(3)<br>
> HO!<br>
> HO!<br>
> HO!<br>

> &gt; n:int = 3;<br>
> &gt; b:lambda() = closure() {<br>
> 　　for(i:=0; i&lt;n; i++) {<br>
> 　　　　println("HO!");<br>
> 　　}<br>
> 　　n = 999;
> }<br>
> &gt; b()<br>
> HO!<br>
> HO!<br>
> HO!<br>
> &gt; n<br>
> 999<br>

closureはlambdaの一種なので型名はlambdaで書くことになっています。closureのほうは親のnという変数にアクセスできています。また、親の変数を書き換えることも可能です。
戻り値も作ることができます。以下を見てください。

> &gt; a:lambda(int):int = lambda(n:int):int {<br>
> 　　return n * 2;<br>
> }<br>
> &gt; a(123)<br>
> 246<br>

lambda(n:int):intでintをnを引数として戻り値がint型のlambdaを作っています。この場合中身は引数の2倍を返すlambdaなのでa(123)とすると246が返されています。

# lambdaクラスの糖衣構文

メソッドの引数となるlambdaオブジェクトを作る場合記述が煩雑になる場合があります。その為糖衣構文が用意されています。以下の様に書きます。

3.times() { println("HO!"); };<br>
<br>
sum := 0; list { 1, 2, 3 }.each() {|n:Integer| sum + = n }<br>
<br>
str := ""; list { 1, 2, 3 }.map() {|n:Integer|:Anonymous return n.toString(); }.each() {|n:Anonymous| str.append(n.cast("String")); }<br>
<br>
Ruby風の書き方となっております。最後の引数にブロックを取るメソッドはこのように記述できます。

この場合メソッドの()は省略することができます。

> list { 1,2,3}.each {|n:Integer| println(n.toString()) }<br>

# 型推論

Cloverの型推論にはローカル変数の型推論、ブロックオブジェクトへの型推論の2種類があります。まずはローカル変数の型推論です。

> a:int = 2;<br>

は

> a := 2;<br>

と書くことが出来ます。右辺値の型に応じて変数の型が宣言されます。<br>

もう一つのブロックオブジェクトへの型推論ですが、以下のようになります。<br>

> a:lambda(int,int):int = lambda (a:int, b:int) { return a + b }<br>

returnされた型に応じてブロックオブジェクトの戻り値の型が決定されます。（戻り値の:intを省略できる)<br>

# return文の省略

メソッドのreturn文は省略することが出来ます。最後に実行された値がreturnされます。
lambdaのreutrn文も戻り値の型を明示した場合は省略することができます。

> def get():int { 123 }<br>

getは123を返します。

> a:lambda():int = lambda() { 123 }<br>

a()は123を返します。

#メソッドブロックの型推論

メソッドブロックでは引数と戻り値を省略できます。引数はit,it2,it3,....として宣言されます。

> slist{1,2,3}.each { it.toString().println() }<br>
1<br>
2<br>
3<br>

> a:SortableList<String> = slist{1,2,3}.map { it.toString() }<br>

となります。

# regexクラス

正規表現のプリミティブ型です。正規表現はString型でしか使わないためString型と一緒に解説します。正規表現とは文字列処理に使うもので、以下のようなものがあります。

メタ文字

> \\A	文字列先頭<br>
> \\Z	文字列末尾<br>
> \\b	単語境界<br>
> \\B	単語境界以外<br>
> \\w	英数字と '_'(アンダースコア)<br>
> \\W	英数字と '_'(アンダースコア)以外<br>
> \\s	空白文字 ( ' '(スペース), '\t', '\n', '\r' )<br>
> \\S	空白文字以外<br>
> \\d	数字 (0...9)<br>
> \\D	数字以外<br>
> \\t	タブ文字<br>
> \\n	改行文字 (\0x0d)<br>
> \\r	復帰文字 (\0x0a)<br>
> \\xHH	2桁の16進数(HH)で指定される文字コード<br>

例えば\\dは1から9を全部を表します。例えば9999は\\d\\d\\d\\dにマッチします。

> ^	行頭<br>
> $	行末<br>
> \b	単語の区切り<br>
> \B	単語の区切り以外<br>

例えば^\\dは行頭に来る数値だけにマッチします。

> {n,m}	n回以上、m回以下の繰り返し<br>
> {n,}	n回以上の繰り返し<br>
> {n}	n回の繰り返し<br>
> \*	0回以上の繰り返し ({0,}に同じ)<br>
> \+	1回以上の繰り返し ({1,}に同じ)<br>
> \?	0または1回の繰り返し ({0,1}に同じ)<br>

例えばba+はbaaやbaa, baaaaaにマッチます。ba{1,2}だとbaとbaaのみです。

> [a-z]	'a' から 'z' までの英小文字のどれかにマッチ<br>
> [A-Z]	'A' から 'Z' までの英小文字のどれかにマッチ<br>
> [a-zA-Z]	英小文字または英大文字のいずれかにマッチ<br>
> [0-9]	'0' から '9' までのいずれかの数字にマッチ<br>
> [a-zA-Z0-9]	数字または英文字のいずれかにマッチ<br>
> [\]\-]	] または - にマッチ<br>

例えば[a-zA-Z]+だと英単語にマッチします。

> (strings)	strings が一つのグループ<br>
> (str1| str2 )	str1またはstr2 にマッチ<br>

Clover2の正規表現はpcreを使っているのでperl5と互換性があります。ここでは以上にしておきます。詳しくは他のページに解説を譲ります。

次にString型で正規表現を使っているメソッドを解説します。

String.matchは文字列が正規表現にマッチするかどうかbool値で戻り値を返します。trueだとマッチしたということを表し、falseだとマッチしなかったと表します。

> &gt; "ABC".match(/\\d/)<br>
> false<br>
> &gt; "ABC".match(/^A/)<br>
> true<br>

正規表現は/.../と表現します。"ABC"は数値でないため\\dにはマッチしません。そのためfalseが返っています。ABCは行頭にAが来ているため^Aにはマッチします。そのためtrueが返っています。グループ化文字列を取りたい場合は以下の様にします。グループ化文字列とはマッチした正規表現で()で囲んだ部分の文字列を言います。

> &gt; group_strings := new EqualableList&lt;String&gt;();<br>
> list {}<br>
> &gt; "ABCABCABC".match(/^A(..)/, group_strings);<br>
> true<br>
> &gt; group_strings<br>
> list {BC}<br>

/^A(..)/でAの次に来る任意の２文字はBCなのでgroup_stringsにBCが入っています。

String.subは文字列を変換するメソッドで以下の様に使います。

> &gt; "ABCABCABC".sub(/^A/, "B")<br>
> BBCABCABC<br>

/^A/で行頭のAを表します。それを"B"に変換しています。グループ化した文字列を得たい場合は以下の様にしてください。

> &gt; group_strings = new EqualableList&lt;String&gt;();<br>
> list {}<br>
> &gt; "ABCABCABC".sub(/A(..)/g, "B", group_strings);<br>
> BBB<br>
> &gt; group_strings<br>
> list {BC,BC,BC}<br>

/A(..)/はAで始まり任意の一文字が二つものという意味です。/A(..)/の後にgがついていますが、gがついていると１回マッチすると処理を終わるのではなく、マッチが終わるまで何回も繰り返します。
(..)の()はグループ化でこの場合group_stringsに入れたい文字列を指定します。/A(..)/でABCがマッチしているのでBCが3個group_stringsに入っています。

gなどの正規表現のオプションには以下があります。

> m  複数行モード - ^ と $ が内部的な行にマッチします<br>
> i  大小文字の違いを無視します<br>
> s dotall<br>
> A anchored<br>
> D dollar_endonly<br>
> U ungreedy<br>
> x  読みやすさの拡張 - 空白やコメントを自由に置けます<br>
> g  グローバル - マッチするものすべて<br>

詳しくはpcreのマニュアルを見てください。作者もgとiとm以外はあまりわかっていません、、、、。

subにはlambda式もとることができます。

> &gt; "ABCABCABC".sub(/A(.)(.)/g, lambda(match_string:String, group_strings:EqualableList&lt;String&gt;):String {<br>
>     return "A".append(group_strings.join("+"));<br>
> })<br>
> AB+CAB+CAB+C<br>

/A(.)(.)/gとしているため、この正規表現にマッチするごとにlambda式が実行されます。lambda式の戻り値が変換結果です。引数はこの場合match_stringにABCというマッチした文字列全体が、group_stringsに{B,C}が入っています。group_strings.join("+")でB+Cが返されるため、"A".append(group_strings.join("+"))でAB+Cがlambda式の戻り値です。この文字列を変換結果にしてA(.)(.)にマッチする文字列が変換されます。

次にString.scanを解説します。String.scanは文字列から任意の文字列を取り出すメソッドです。例を見ていただいたほうが早いです。

> &gt; "ABC".scan(/./)<br>
> list {A,B,C}<br>

scan(/./)によって一文字ずつ文字がとられてlistになっています。/./は任意の一文字を表すためです。scanはgをつけなくても正規表現のマッチを繰り返します。もう一つ例を見てみましょう。

> &gt; "ABC123ABC345".scan(/\\d\\d\\d/)<br>
> list {123,345}<br>

scan(/\d\d\d/)によって数値３桁を取り出すことができます。lambda式を取ることもできます。

> &gt; "ABC123ABC345".scan(/\\d\\d\\d/, lambda(match_string:String, group_strings:EqualableList&lt;String&gt;>): String {<br>
> 　　return match_string.scan(/./).join("+");<br>
> });<br>
> list {1+2+3,3+4+5}<br>

lambda式の戻り値がscanの戻り値のListの要素一つ一つになります。group_strings:EqualableList&lt;String&gt;は()で囲った部分の正規表現がある場合、()内にマッチした文字列がはいります。(グループ化といいます）

次にString.splitの解説に移ります。String.splitは文字列を区切り文字列で分けることができるメソッドでちょうどscanの逆だと考えることもできます。例を見てみましょう。

> &gt; "ABC\nDEF\nGHI\n".split(/\\n/);<br>
> list {ABC,DEF,GHI}<br>

この場合改行文字でsplitしているためテキストの各行を取ることができます。もう少し例を見ましょう。

> &gt; "ABC,DEF,GHI\nJKL,MNO,PQR\nSTU".split(/,|\\n/);<br>
> list {ABC,DEF,GHI,JKL,MNO,PQR}<br>

カンマ区切りで各行に英単語がありますが、英単語だけ取り出しています。/,|\\n/は,と改行文字が区切りのためです。

splitにもlambda式を取ることができます。

> &gt; "ABC,DEF,GHI".split(/,/, lambda(match_string:String):String {<br>
> 　　return match_string.chars(0).toString();<br>
> });<br>
> list {A,D,G}<br>

match_stringにマッチした文字列が入っているため、その先頭の文字をchars(0)で取って返しています。lambda式の戻り値がsplit自体の戻り値の要素の一つになります。

次にindexOfの解説に行きたいと思います。indexOfはマッチする文字列のオフセット(先頭からのインデックス）を返します。見つからなかった場合は-1を返します。

> &gt; "ABC123".indexOf(/\\d\\d\\d/)<br>
> 3<br>
> &gt; "ABC".indexOf(\\d\\d\\d)<br>
> -1<br>

indexOf()の戻り値が-1かどうかを判定すれば、ある部分文字列が文字列に含まれるかどうかを判定することができます。

以上です。

# ファイルクラス

ファイルクラスとはファイルにデータを書き込んだり、読み込んだりすることができるクラスです。System.readやSystem.openのシンプルなラッパークラスで、特に便利なメソッドは用意していません。

ファイルに書き込むためには以下の様にします。

> &gt; file:File = new File("x.txt", System.O_CREAT|System.O_TRUNC|System.O_WRONLY, 0644);<br>
> &gt; file.write(B"ABC");<br>
> 3<br>
> &gt; file.close();<br>
> &gt; cat("x.txt")<br>
> ABC<br>

System.O_CREAT|System.O_TRUNC|System.O_WRONLYはファイルをopenするときのフラグで書き込みモードでオープンするという意味です。(O_TRUNCはファイルを上書きするという意味があるためx.txtがすでにあるなら消えてしまいます)file.write(B"ABC")というのはB"ABC"というバッファをファイルに書き込むという意味です。B""はBufferクラスの値の表現です。Bufferクラスは解説していませんが、Stringとは違い生のテキストやバイナリファイルを扱うことができます。Stringから変換する場合は"ABC".toBuffer()などとします。この場合は単なるアルファベット3文字をデータとして持つBufferオブジェクトを生成してファイルに書き込んでいます。書き込んだ後はcloseしています。closeはなくてもプログラム終了時に行われますが、一つのプロセスがopenできるファイルの数は限られているはずなので、使った後はcloseするのが普通です。あとclose時にファイルに実際に書き込まれることになる場合もあるようなので（不確かな情報ですが）ファイルを使い終わったあとはcloseしてください。cat("x.txt")で実際にx.txtにABCが書き込まれていることが確認できました。<br>

ファイルをオープンしないで書き込むこともできます。

> &gt; File.write("x.txt", "ABC\\nDEF\\nGHI\\n".toBuffer());<br>
> 12<br>
> &gt; cat("x.txt")<br>
> ABC<br>
> DEF<br>
> GHI<br>

この場合O_TRUNCが内部で指定されているため、強制的に上書きされることに注意してください。ファイルのパーミッションを指定したい場合は以下の様にします。

> &gt; File.write("x.txt", B"ABC", 0777);<br>
> 3<br>

ファイルのパーミッションについてはUNIXの基礎ですので、検索して学んでください。この場合0777なので他のユーザーからも書き込み権限があります。

次に読み込む場合について解説します。

> &gt; file2:File = new File("x.txt");<br>
> &gt; data:Buffer = file2.read();<br>
> ABC<br>
> DEF<br>
> GHI<br>
> &gt; file2.close();<br>
> &gt; data.toString().print()<br>
> ABC<br>
> DEF<br>
> GHI<br>

readにはサイズをread(3)などと指定すれば、指定したバイト数だけファイルを読み込めます。<br>

ファイルをオープンしないファイルの読み込み方法もあります。

> &gt; File.read("x.txt")<br>
> ABC<br>
> DEF<br>
> GHI<br>

ただしreadにしろwriteにしろバッファリングなどは行っていないため、とても大きなファイルの処理などで速度が出るかはわかりません。そのあたりはユーザー任せになっています。<br>

ファイルの読み書きは以上です。

# パスクラス

Pathクラスはファイルのパスを表すクラスです。オブジェクトの値の表現はp"src/"などとpの後にダブルクォートで囲まれた文字列です。
早速メソッドを紹介していきましょう。

> &gt; p"src/main.c".realpath()<br>
> /home/ab25cq/repo/clover2/src/main.c<br>

realpath()は絶対パスを返します。一つ注意したい点はファイルが存在している必要がある点です。もし、存在しないファイルの絶対パスが必要な場合は一時的にtouchなどでファイルを作り、realpathメソッドを読んだ後に、消してしまうという方法があります。

> &gt; p"src/main.c".dirname()<br>
> src<br>

dirname()はパスのディレクトリ部分のパスを返します。

> &gt; p"src/main.c".basename()<br>
> main.c<br>

basename()はパスのファイル名の部分のパスを返します。

> &gt; p"src/main.c".extname()<br>
> c<br>

extname()は拡張子を返します。UNIXのファイル名には拡張子は無く、単なるファイル名の一部ですが、慣習的に拡張子のように.の後にファイルの種別表す文字列をつけます。extname()はそれを返します。

> &gt; p"src/main.c".read()<br>
> ... main.c の中身 ...<br>

read()はファイルをすべて読み込みBufferオブジェクトに格納して返します。File.readでもいいのですが便利なので、一応作っています。

> &gt; p"x.txt".write(B"ABC")<br>
> 3<br>
> &gt; cat("x.txt")<br>
> ABC<br>

writeは逆にBufferオブジェクトをファイルに書き込みます。ファイルのパーミッションは0644で書き込まれます。File.writeと同じくSystem.O_TRUNCフラグがつけられているためファイルは上書きされます。注意が必要です。

> &gt; p"x.txt".chmod(0777)<br>
> &gt; ls("-al", "x.txt")<br>
> -rwxrwxrwx 1 ab25cq ab25cq 3 3月 2 11:34 x.txt<br>

chmodはファイルのパーミッションを変えます。0777なので-rwxrwxrwxとなっています。chmodの仲間にlchmodがあります。この場合対象がシンボリックリンクだった場合はシンボリックリンク自身のパーミッションを変えます。

> &gt; p"x.txt".chown(1000, 1000)<br>

chownはファイルの所有者を変えます。一つ目の引数がユーザーIDで２つ目がグループIDです。ユーザーIDは/etc/passwdにグループIDは/etc/groupに書き込まれています。ルート権限がないと使うことはないでしょう。ユーザー名からユーザーIDを得たい場合は/etc/passwdを読み込んでscanなりを使えばいいでしょう。もしくはPathクラス自体にそのようなメソッドを作ると便利かもしれません。そのあたりはユーザーの皆様に任せます。lchownはシンボリックリンク自体のファイルの所有者を変えます。

> &gt; p"x.txt".unlink()<br>
> &gt; ls("x.txt")<br>
> ls: x.txtにアクセスできません：そのようなファイルやディレクトリはありません<br>

unlinkはファイルを削除します。外部プログラムのrmのほうが安全かもしれません。

> &gt; p"src/main.c".access(System.F_OK);<br>
> 0<br>

ファイルが存在しているかどうか確認します。存在しているなら0が返されます。引数にはSystem.F_OK, System.R_OK, System.W_OK, System.X_OKのどれかが使われます。それぞれ、ファイルが存在しているか、読み込めるか、書き込めるか、実行できるかを調べます。

> &gt; p"src/main.c".utime(System.time(), System.time())<br>

utimeはファイルのアクセスタイムと修正時間を変更します。第一引数がアクセスタイム、第二引数が修正時間です。普段使うことはないでしょう。

> &gt; p"src/main.c".fnmatch("\*.c");<br>
> true<br>

> &gt; p"src/main.c".fnmatch("\*.c", 0);<br>
> true<br>

fnmatchはグロブによるファイル名の判定を行います。グロブとはファイル名のパターンマッチングで正規表現とはまた違います。シェルを使っている方なら知っていると思います。MS-DOSではワイルドカードと呼ばれました。グロブには以下のようなものがあります。

> ? あらゆる単一の一文字にマッチする<br>
> \* あらゆる文字列にマッチする<br>
> \[AB\] AとBにマッチする。<br>
> \[A-Fa-f0-9\] \[ABDEFGabcdef0123456789\]と同じ<br>
> \[!A\] A以外の一文字にマッチする<br>

p"src/main.c".fnmatch("\*.c")は\*.cにマッチするためtrueが返っています。fnmatchの二番目の引数はあまり使わないと思いますが以下のようなフラグです。<br>

> System.FNM_NOESCAPE このフラグがセットされていると、バックスラッシュ (\\) をエスケープ文字 ではなく通常の文字として扱う。<br>
> System.FNM_PATHNAME このフラグがセットされていると、 string 中のスラッシュ (/) を pattern にあるスラッシュそのものにだけマッチさせ、 アスタリスク (*) や疑問符 (?) のメタキャラクターや、 スラッシュを含むブラケット表現 ([]) にはマッチさせない。 <br>
> System.FNM_PERIOD このフラグがセットされていると、 string の先頭ピリオド (leading period) は pattern 中のピリオドそのものにしかマッチしない。先頭ピリオドとは、 string の最初の文字位置にあるピリオドのことである。ただし FNM_PATHNAME フラグが同時にセットされている場合には、スラッシュの直後に続くピリオド も先頭ピリオドとみなされる。 <br>
> System.FNM_FILE_NAME これは FNM_PATHNAME に対する GNU での同義語である. <br>
System.FNM_LEADING_DIR このフラグは GNU での拡張である。これがセットされている場合には、 パターンが string の最初の部分 (にスラッシュを付けたもの) にマッチすれば、 マッチしたものとみなされる。 このフラグは主として glibc で内部的に使用するもので、そのためにのみ実装されている。 <br>
> System.FNM_CASEFOLD このフラグは GNU での拡張である。これがセットされている場合には、 パターンのマッチに大文字小文字が区別されない。 <br>

僕もよくわかってません。manからコピーしてきました。まれに必要になるかもしれません。細かなファイル名の処理は正規表現を使ったほうがいいと思いますが、、、、。

> &gt; p"x.txt".link("z.txt");<br>
> &gt; ls("-al", "z.txt");<br>
> -rw-r--r-- 2 ab25cq ab25cq 4  3月 12:06 z.txt<br>

linkはハードリンクを作ります。x.txtからz.txtへのハードリンクが作られました。ハードリンクとは同一のファイルに別の名前を２つ以上作ることができる機能です。この場合x.txtとz.txtは同一のファイルです。

> &gt; p"x.txt".symlink("y.txt");<br>
> &gt; ls("-al", "y.txt");<br>
> lrwxrwxrwx 1 ab25cq ab25cq 5 3月 2 12:09 y.txt -> x.txt<br>

symlinkはシンボリックリンクを作ります。Windowsでいうショートカットですね。この場合x.txtとy.txtは同一のものではありませんがy.txtにアクセスされるとリンクが辿られてx.txtとして扱えます。

> &gt; p"y.txt".readlink()<br>
> x.txt<br>

readlinkはシンボリックリンクがさしているファイル名を読み込んで返します。

> &gt; p"y.txt".rename("y2.txt")<br>
> &gt; ls("-al", "y2.txt")<br>
> lrwxrwxrwx 1 ab25cq ab25cq 5 3月 2 12:13 y2.txt -> x.txt<br>

reanmeはファイル名を変更します。

> &gt; p"x.txt".truncate(1ul)<br>
> &gt; cat("x.txt")<br>
> A<br>

truncateはファイルを引数の数だけ短くします。この場合1ulなので1文字に縮められてます。引数はulong型です。（ファイルのサイズは64bitまであるので）

> &gt; p"src/".chdir();<br>

chdir()はカレントディレクトリを変更します。シェルでいうcdですね。Clover2にはcdは用意していないため、これでカレントディレクトリを変更してください。Globalクラスにcdというクラスメソッドを作ったりしてもいいかもしれません。

> &gt; p"my_dir".mkdir();<br>
> &gt; ls("-dl", "my_dir");<br>
> drwxr-xr-x 2 ab25cq ab25cq 4096 3月 2 12:34 my_dir/<br>

ディレクトリを作成します。パーミッションは0755です。別のパーミッションで作りたい場合は第一引数に0700などと指定してください。

> &gt; p"my_dir".rmdir();<br>
> &gt; ls("-dl", "my_dir");<br>
> ls: my_dir/にアクセスできません: そのようなファイルやディレクトリはありません<br>

ディレクトリを削除します。

> &gt; p"src/".entries()<br>
> list {src/byte.c,src/exception.c,src/script_ctime.c,src/constant.o, .... ,src/code.c }<br>

ディレクトリのファイルの一覧をSortableList&lt;String&gt;型で返します。

> &gt; p"src/".glob("\*.c")<br>
> list {src/byte.c,src/exception.c,src/script_ctime.c,...,src/code.c }<br>

グロブにマッチするファイルの一覧をSortableList&lt;String&gt;型で返します。

# ディレクトリクラス

ディレクトリのクラスです。Fileクラスと同じくopenしてclosedirする方法と一度にファイル名の一覧にアクセスする方法の二つあります。基本的に一度にファイル名の一覧を得る方法しか使わないと思います。

> &gt; dir:Directory = new Directory("src/");<br>
> &gt; dir.readdir();<br>
> byte.c<br>
> &gt; dir.closedir();<br>

readdir()はnullを返すまでファイル名の一覧を返し続けます。普通はwhile文でnullを返すまでループさせるでしょう。次に一覧を一回で得る方法を紹介します。

> &gt; Directory.entries("src/");<br>
> list {src/byte.c,src/exception.c,src/script_ctime.c,...,src/code.c}<br>

entriesでSortableList&lt;String&gt;型のファイル名の一覧が得られます。第一引数が対象のディレクトリです。

> &gt; Directory.glob("src/", "\*.c");<br>
> list {src/byte.c, ..., src/code.c}<br>

globはグロブにマッチするファイル名の一覧が得られます。第一引数は対象のディレクトリです。第二引数がグロブです。

> &gt; Directory.glob("\*.clc");<br>
> list {./File.clc,./Container.clc,./Fundamental.clc,./Command.clc,./String.clc,./MyOwnLibrary.clc,./x.clc}<br>

globを一つの引数で使うとカレントディレクトリでグロブにマッチするファイル名の一覧が得られます。

# 対話的なプログラムの実行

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

# シェルモード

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

# バッファークラス

Stringクラスは文字列を表すクラスですがバッファークラスはバイト列を表すクラスです。内部的にはpointerオブジェクトにmallocしてメモリを確保しています。使い方は以下です。

> &gt; a:Buffer = new Buffer(3.to_ulong);<br>
> &gt; a.append('A'.to_byte);<br>
> &gt; a.append('B'.to_byte);<br>
> &gt; a.append('C'.to_byte);<br>
> &gt; a<br>
> ABC<br>

注意してほしいのはnull-terminatedされないことです。toString()されるときはnull-terminatedされますが、バッファは上の例だとABCのみ入っていて末尾に0は入っていません。
Bufferオブジェクトもappendできます。

> &gt; a:Buffer = new Buffer(3.to_ulong);<br>
> &gt; a.append(B"ABC");<br>
> &gt; a<br>
> ABC<br>

Bufferクラスのオブジェクト表現はB""です。Bufferクラスは大きさは決まっていなくappendされると自動的に新しくメモリが確保されます。その時reallocされるので、self.bufferのさすメモリは変わる可能性があることに注意してください。<br>
charsでoffset(先頭メモリからのインデックス)によるデータのアクセスができます。戻り値はbyteです。<br>

> &gt; a:Buffer = B"ABC";<br>
> ABC<br>
> &gt; a.chars(0)<br>
> 65<br>
> &gt; a.chars(1)<br>
> 66<br>
> &gt; a.chars(-1)<br>
> 67<br>

equalsでBufferオブジェクト同氏を比較できます。

> &gt; B"ABC".equals(B"ABC")<br>
> true<br>
> &gt; B"ABC".equals(B"DEF")<br>
> false<br>

subBufferで部分バッファがとれます。

> &gt; B"ABCDEF".subBuffer(1,3);<br>
> BC<br>
> &gt; B"ABCDEF".subBuffer(3,-1);<br>
> DEF<br>

-1は末尾を表します。<br>

# ライブラリリファレンス

とりあえず、ソース見てとしか。ソースに含まれるFundamental.clc→Container.clc→String.clc→Command.clc→MyOwnLibrary.clcの順にレイヤーが重ねられてます。順にみていけば、何とかなるでしょう。主なメソッドは上記で解説しています。また、余力があれば、書いていきます。

# 言語仕様の変更点

2017年10/27<br>
コアライブラリの上書きしたソースファイルのコンパイル時に-no-load-fundamental-clasessという引数が必要でしたが-coreにしました。
ちょっと長かったので、、、。
一応-no-load-fundamental-classesという引数も残してあります。<br>

2017年10/11<br>
ブロックが block { a := 123 } などから { a := 123 } に変更されています。ブロックは戻り値を返すようになりました。最後に実行された式の値がブロックの戻り値です。a := { 123 }; System.assert(a == 123)は真です。<br>
ブロックの表記が変わったので配列の表記が変わってます。 { 1, 2, 3 }から[ 1, 2, 3 ]となっています。リストなどはlist { 1, 2, 3 }から変わっていません。<br>
if文が戻り値を返すようになりました。a := if(true) { 123}; System.assert( a == 123 )は真です。<br>
変更申し訳ないです。Kotlinが気に入ってましてClover2をKotlinの言語仕様に近づけるため、これからもしばらく言語仕様の変更があると思います。Kotlinのような表記ができるようになったら、version 5.0としてリリースして言語仕様を固定したいと思います。申し訳ないです。<br>

2017年10/2<br>
String.subのブロックの引数が2つ目から末尾になっています。ブロックの糖衣構文に対応するためです。すみません。あとブロックを引数に取るsplitでgroup_string:Array<String>のブロックの引数は廃止されています。意味が無いためです。<br>

# あとがき
やっと着いたぜ、銀河系（by 「月下の棋士」という漫画)<br>
とりあえず、完成しました。ようやくあとがきが書けます。Clover2を作った主な動機はとにかくCloverは便利だけれども処理速度がでないというところから、です。そのため、Clover2で速度的に問題になりそうなところは徹底的に簡素化しました。言語仕様はシンプルで自慢の仕様です。method callもコンパイル時にメソッドがほとんどの場合特定できるためmethod callはこれ以上速くできないくらいです。インターフェースのmethod callは動的に行われますがハッシュテーブルをO(1)で辿るだけで速度面では問題ないと思います。あとはCloverと違いlambdaやclosureが第一級のオブジェクトです。そのあたりは自画自賛ですが、よくできたと思います。最初はLLVMを意識して作っていましたが、作っているうちにLLVM化は頓挫してしまいました。その代りインタプリタを作りました。Clover2はopen classのため思った通りのメソッドをシェルに簡単に追加することができます。そのあたりは大変便利です。<br>
しかし、まだまだやり残しはあります。LLVM化もですが、正規表現で大きなファイルを処理する場合速度がでません。Clover2のソースのカレントディレクトリでp"src/".glob("*.c").grep(/main/)などとすると処理が固まります。そのあたりを課題にversion 1.5を目指して改良を続けたいと思います。僕にとってはこれが最後のプロジェクトになります。もう新規プロジェクトは行いません。UNIXのプロジェクトはmfiler,mfiler2,mfiler3,mfiler4,xyzsh,cloverと15年ほどしていますが、これからは、ちょっとずつClover2を改良して余生を過ごしたいと思います。PythonやRaspberry Pi辺りにも興味があるので、Pythonの勉強をしたり、Raspberry Piで電子工作したり、これからもClover2をお供に自由にコーディングを行っていきたいと思います。<br>
最後に趣味としてのコーディングを容認してくれて優しく見守ってくれた妻や（たまにやりすぎで怒られたりしますが）FedoraのVPSサーバーを貸してくれたyashの作者であるまじかんとさん(大部分はこのサーバーでClover2の開発を行っていました)、コーディングばかりしていた青春時代、金銭面で世話をしてくれた両親に感謝します。あとは仕事面で助けてくれたり、私事の相談事に乗ってくれたりしてくれている職場の同僚にも感謝したいと思います。<br>
<br>
それではenjoy programing!<br>

# 現在

開発日誌書いてます。<br>
リンクはこちら→ <a href="http://daisukeminato.hatenablog.jp">Clover2開発日誌</a><br>
<br>
2017/8/14<br>
LLVMでのJITの高速化が完成しました。3倍くらいの速度がでます。詳しくは上のブログを読んで下さい。

2017/5/30<br>
LLVMでJITできるようになってます。

2017/03/21<br>
LLVMでJITをしようとしています。とりあえず、LLVMのtutorialでLLVMを学んでいます。1年くらいかけるつもりで、のんびりと進めていきます。
とりあえず、僕の遅いサーバーでp"src/".glob("*.c").grep(/main/)が3秒程度、3000行のテキストのsplitが1秒以下を目指しています。
あとはヒープのアルゴリズムの改良とかですかね。とにかく、処理速度が遅いので、改善したいと思います。
インタプリタが便利なので、ぜひ--with-interpreterをつけてコンパイルしてください。もしかするとシェルの代わりとして使えるかもしれません。Signal Interruptの判定コードが付加されますが、それほどの速度低下はありません。

2017/04/05<br>
LLVMでJITできるように開発を進めています。./configure --with-jitとするとJITが有効になりますが、まだ加算や文字列の生成くらいしか実装していません。あと./configure --with-optimizeがバグってましたが、修正しています。--with-optimizeが有効になるとLLVMを使わなくても3000行のテキストのsplitが1秒以下になりました。最適化万歳。p"src/".glob("*.c").grep(/main/)は相変わらず13秒程度かかります。JITに期待ですね。JITの開発は軌道に乗ってきています。method定義にjitオプションをつけるとmethodがJITされるようになります。

# 作者の情報
湊 大典 京都府亀岡市在住 会津大学出身 介護福祉士 昭和53年2月21日生まれ 既婚。