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
