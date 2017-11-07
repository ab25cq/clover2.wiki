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
