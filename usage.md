# 使い方

## HELLO WORLD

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

## ソースコード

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

## オープンクラスとincludeとmixin-layersスタイルコーディング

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

## クラスファイルの登録

クラスファイルの検索パスはカレントディレクトリと$HOME/.clover2となります。どのディレクトリからでもクラスを参照したい場合はclclファイルを$HOME/.clover2にコピーしてください。あとJITを有効にしている場合はダイナミックライブラリのコピーも必要になります。lib[クラス名].so, lib[クラス名].so.1.0.0を$HOME/.clover2にコピーしてください。無くても動いてしまいますがJITが有効にならずに動いてしまいます。

----

[<< 前 Home](Home) [>> 次 構文](syntax)
