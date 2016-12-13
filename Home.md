Welcome to the clover2 wiki!

## 1. 始めに。

Clover2を使い始めようとするあなたへ。この言語はJavaやC#と同じようにコンパイラと仮想マシンによって構成されます。
コンパイルをするためコンパイル時に型チェックを行うことができます。
そのうえでRubyやPythonのような使いやすいライブラリを使うことができるように設計されています。
正規表現やlambda、closureなどは第一級クラスオブジェクトです。リテラルでも使うことができ、メソッドの引数としても渡せます。
プリミティブな配列もありますが、ListやHashもリテラルで使うことができます。
まあ、簡単に言うとRubyみたいな使い勝手を持ったJavaのような感じです。
まだまだライブラリは整備されてませんが、サーバーの管理に気軽に使ってもらえると嬉しいです。

## 2. サンプルコード

## 3. 動作環境
64bitのコンピュータが望ましいです。筆者は32bitのコンピュータでは動作確認を行っていません。
あとはコンパイラにclangを使ってください。gccでも動作確認を行ってません。多少のCの知識があればgccでコンパイルさせることは
難しくないと思います。
つまり今どきのclangが入った64bitのコンピュータ上で動くFedoraやubuntuでの動作が望ましいということです。

## 4. 依存ライブラリ
コンパイル前に依存しているライブラリの開発版のインストールが必要です。math, iconv,pcreの3つのライブラリが必要です。
Fedoraでしたら、ライブラリ名-develが開発版になります。Debian系(ubuntuなど)はライブラリ名-devのはずです。
詳しくは検索して調べてください。
ちなみにmathは数学用の関数、iconvは多言語化、pcreは正規表現のライブラリです。

## 5 コンパイル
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

## 6 ソースコード

clover2のソースコードには2種類あります。一つがクラスを定義したソースファイルで拡張子はclcとしてください。
もう一つは実行用のソースコードで拡張子はclとしてください。コンパイルには拡張子がclcファイルは`cclover2 -class hoge.clc`
拡張子がclファイルのファイルは`cclover2 hoge.cl`とします。例えば
> 
> &gh; vim HelloWorld.clc<br>
> class HelloWorld {<br>
> 　　def printHelloWorld(): static {<br>
> 　　　　println("HELLO WORLD");<br>
> 　}<br>
> }<br>

> vim HelloWorld.cl
>
>HelloWorld.printHelloWorld();

という２種類のソースファイルを作るとすると、コンパイルは
`cclover2 -class HelloWorld.clc; cclover2 HelloWorld.cl`
とします。HelloWorld.clclというクラスファイルとHelloWorld.cloという実行用のファイルが作られます。
エラーがなければ
`clover2 HelloWorld.clo`
でHELLO WORLDが出力されるはずです。
２種類あるので、めんどくさいと思われるかもしれませんが、複雑なアプリケーションを作る場合はclcファイルを編集してクラスを作り
気軽にスクリプトを作りたいときはclファイルだけ編集することを想定してます。
なので、この例でいえば単にHELLO WORLDしたいだけなら

`> vim HelloWorld.cl

println("HELLO WORLD");

> cclover2 HelloWorld.cl
> clover2 HelloWorld.clo
HELLO WORLD
`
でいいです。

## 7. 文法

### 7.1 コメント

/*と*/で囲まれた部分（複数行可能）がコメントになります。
あと一行のコメントは#から始まり行末(\n)までです。

## 20. あとがき

## 21. 作者の情報
湊 大典 京都府亀岡市在住 会津大学出身 介護福祉士 昭和53年2月21日生まれ 既婚。