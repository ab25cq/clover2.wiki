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
