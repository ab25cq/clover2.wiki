Welcome to the clover2 wiki!

## 1. 始めに。

Clover2を使い始めようとするあなたへ。この言語はJavaやC#と同じようにコンパイラと仮想マシンによって構成されます。
コンパイルするためコンパイル時に型チェックを行うことができます。
そのうえでRubyやPythonのような使いやすいライブラリを使うことができるように設計されています。
正規表現やlambda、closureなどは第一級クラスです。リテラルでも使うことができ、メソッドの引数としても渡せます。
プリミティブな配列もありますが、ListやHashもリテラルで使うことができます。
まあ、簡単に言うとRubyみたいな使い勝手を持ったJavaのような感じです。
まだまだライブラリは整備されてませんが、サーバーの管理に気軽に使ってもらえると嬉しいです。

## 2. サンプルコード

## 3. 動作環境
64bitのコンピュータが望ましいです。筆者は32bitのコンピュータでは動作確認を行っていません。
あとはコンパイラにclangを使ってください。gccでも動作確認を行ってません。多少のCの知識があればgccでコンパイルさせることは
難しくないと思います。
つまり今どきのclangが入った64bitのコンピュータ上で動くFedoraやubuntuでの動作が望ましいということです。

## 4. コンパイル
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

## 15. あとがき