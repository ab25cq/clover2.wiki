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
