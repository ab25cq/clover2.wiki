# 型推論

Cloverの型推論にはローカル変数の型推論、ブロックオブジェクトへの型推論の2種類があります。まずはローカル変数の型推論です。

> a:int = 2;<br>

は

> a := 2;<br>

と書くことが出来ます。右辺値の型に応じて変数の型が宣言されます。<br>

もう一つのブロックオブジェクトへの型推論ですが、以下のようになります。<br>

> a:lambda(int,int):int = lambda (a:int, b:int) { return a + b }<br>

returnされた型に応じてブロックオブジェクトの戻り値の型が決定されます。（戻り値の:intを省略できる)<br>

# メソッドブロックの型推論

メソッドブロックでは引数と戻り値を省略できます。引数はit,it2,it3,....として宣言されます。

> slist{1,2,3}.each { it.toString().println() }<br>
1<br>
2<br>
3<br>

> a:SortableList<String> = slist{1,2,3}.map { it.toString() }<br>

となります。

----

[<< 前 型推論](typing) [>> 次 ライブラリリファレンス](libraries)
