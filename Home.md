Welcome to the clover2 wiki!

## 1. 始めに。

Clover2を使い始めようとするあなたへ。この言語はJavaやC#と同じようにコンパイラと仮想マシンによって構成されます。
コンパイルをするためコンパイル時に型チェックを行うことができます。
そのうえでRubyやPythonのような使いやすいライブラリを使うことができるように設計されています。
正規表現やlambda、closureなどは第一級クラスオブジェクトです。リテラルでも使うことができ、メソッドの引数としても渡せます。
プリミティブな配列もありますが、ListやHashもリテラルで使うことができます。
まあ、簡単に言うとRubyみたいな使い勝手を持ったJavaのような感じです。
まだまだライブラリは整備されてませんが、サーバーの管理に気軽に使ってもらえると嬉しいです。

## 2. サポートしている機能
1. プリミティブクラスと普通クラスの2種類あり、プリミティブクラスはヒープを使いません。メソッド呼び出しも無く演算子のみサポートしていてプリミティブクラスの値への処理は高速です。しかしboxingやunboxingがありプリミティブクラスにメソッドコールを行ったときやコンテナライブラリに値を追加する場合などはboxingされてプリミティブクラスの使いずらさを軽減しています。逆に演算子の対象になった場合はunboxingされます。
2. 関数型言語のようにLambdaやclosureは第一級オブジェクトです。正規表現も第一級オブジェクトです。
3. 簡易なGenericsがあります。JavaのGenericsを簡素にしたようものです。コンパイル時のみGenerics情報があり、実行時には消えているので効率的です。
4. 簡略化のために継承はありません。インターフェースとクラスとモジュールのみあります。そのためインターフェースに対するメソッド呼び出し以外はすべてコンパイル時にメソッドが特定でき効率的です。
5. オープンクラスです。組み込みのクラスを含む全てのクラスに後からメソッドやフィールドを追加することができます。同名のメソッドを定義することができ、mixin-layersスタイルのような差分プログラミングをすることができます。

## 3. サンプルコード

## 4. 動作環境
64bitのコンピュータが望ましいです。筆者は32bitのコンピュータでは動作確認を行っていません。
あとはコンパイラにclangを使ってください。gccでも動作確認を行ってません。多少のCの知識があればgccでコンパイルさせることは
難しくないと思います。
つまり今どきのclangが入った64bitのコンピュータ上で動くFedoraやubuntuでの動作が望ましいということです。

## 5. 依存ライブラリ
コンパイル前に依存しているライブラリの開発版のインストールが必要です。math, iconv,pcreの3つのライブラリが必要です。
Fedoraでしたら、ライブラリ名-develが開発版になります。Debian系(ubuntuなど)はライブラリ名-devのはずです。
詳しくは検索して調べてください。
ちなみにmathは数学用の関数、iconvは多言語化、pcreは正規表現のライブラリです。

## 6. コンパイル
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
clover2はライブラリを作り実行時に使うのでlibclover2.soが動的ライブラリの検索パスに含まれる必要があります。
~/libや/usr/local/libを動的ライブラリの検索パスに含ませてください。やり方は検索エンジンでldconfigで検索すると出てくるはずです。

## 7. ソースコード

clover2のソースコードには2種類あります。一つがクラスを定義したソースファイルで拡張子はclcとしてください。
もう一つは実行用のソースコードで拡張子はclとしてください。拡張子がclcファイルは`cclover2 -class hoge.clc`とコンパイルして
拡張子がclファイルのファイルは`cclover2 hoge.cl`とコンパイルします。例えば
<br>
> &gt; vim HelloWorld.clc<br>
> class HelloWorld {<br>
> 　　def printHelloWorld(): static {<br>
> 　　　　println("HELLO WORLD");<br>
> 　　}<br>
> }<br>
> &gt; cclover2 -class HelloWorld.clc<br>
<br>
> &gt; vim HelloWorld.cl<br>
> HelloWorld.printHelloWorld();<br>
> &gt; cclover2 HelloWorld.cl<br>
> &gt; clover2 HelloWorld.clo<br>
> HELLO WORLD<br>

のようになります。`cclover2 -class HelloWorld.clc`はHelloWorld.clclというクラスファイルを作ります。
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

## 8. 文法

### 8.1 クラス

クラスはメソッドとフィールドの集合です。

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

> student_a:Student = new Student("Daisuke Minato", 38);<br>
> student_b:Student = new Student("Rei Ayanami", 14);<br>

student_aはDaisuke Minatoという学生のデータを表し、student_bはRei Ayanamiという学生のデータを表します。
この時def initializeで定義した初期化用のメソッドが呼ばれます。内容は"Daisuke Minato"と38などの引数を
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
printfのところでarrayを使っているのはclover2には可変長引数がないため
printfの第二引数にはArray<Object>を取るためです。とりあえず、そういうものだと思ってください。
前述のとおりStudentクラスの定義はStudent.clcなどとファイル名を付けて保存してください。そのStudentクラスを使うスクリプト本体は
Student.clなどとしてください。コンパイルは

> &gt; cclover2 -class Student.clc
> &gt; cclover2 Student.cl

とします。コンパイル後はStudent.clclという学生のデータ用のクラスファイルとStudent.cloという仮想マシン上で実行するための
バイナリファイルが作成されます。

実行は

> &gt; clover2 Student.clo

です。

### 8.2 クラスフィールド、クラスメソッド

クラスフィールドやクラスメソッドとはクラス固有のフィールドやメソッドのことです。

### プリミティブクラスと演算子

### 文字列クラス

### 配列

### boxingとunboxing

### コンテナライブラリ

### ガベージコレクション

### includeとオープンクラス

### インターフェース

### Generics

### Commandクラス

### dynamic_class

### pointerクラス

### コメント

/\*と\*/で囲まれた部分（複数行可能）がコメントになります。
あと一行のコメントは#から始まり行末(\n)までです。

### フリーフォーマット

clover2はフリーフォーマットです。特に改行や空白には意味がありません。自由に改行や空白を入れてください。

### クラスファイルの登録

クラスファイルの検索パスはカレントディレクトリと$HOME/.clover2となります。どのディレクトリからでもクラスを参照したい場合はclclファイルを$HOME/.clover2にコピーしてください。

## ライブラリリファレンス

## 20. あとがき

## 21. 作者の情報
湊 大典 京都府亀岡市在住 会津大学出身 介護福祉士 昭和53年2月21日生まれ 既婚。