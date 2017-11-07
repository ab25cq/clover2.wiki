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
