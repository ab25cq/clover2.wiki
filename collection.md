# コンテナライブラリ

コンテナライブラリとは値を保持するクラスの集まりです。コレクションとも呼ばれます。コレクションは配列のように複数の値を一つの変数に
入れることができます。
Array, List, Hash, TupleがCloverにはあります。
Arrayは単なる配列のラッパークラスで、プリミティブ型である配列にメソッドコールができるようにするためにあるだけです。
そのため要素の追加や削除をすることができませんが、インデックスによるランダムアクセス（先頭からアクセスするのではなくて要素の真ん中や好きな場所へのアクセス）は配列と同じく最速です。
Listは長さの変えられるコレクションで、要素の追加や削除をすることができます。ただし、インデックスによるランダムアクセスは遅いです。
（先頭の要素から辿ってアクセスされます）。しかし、要素の数を増やしたり削除したりできるためコレクションでは主力となるクラスでしょう。
Hashは他の言語ではMapとも呼ばれて、keyとitemのペアで要素を保持します。keyでのitemへのアクセスは最速です。変数のある値に対応した値の要素を保持することができます。
Tupleは要素の型がそれぞれ違う場合に便利に使えます。他のコレクションライブラリでは同じ型（インターフェース）を持つものしかコレクションできません。(List&lt;Object&gt;などとすれば型の違う要素を入れることができますが)<br>

Arrayは配列のラッパークラスです。配列にメソッドコールを行うとArrayにboxingされます。

> &gt; a:int[] = [ 1, 2, 3 ]<br>
> 3 length array of Integer<br>
> &gt; a.each(lambda(n:Integer) { n.println(); });<br>
> 1<br>
> 2<br>
> 3<br>

要素もboxingされてintからIntegerとなっています。lambda式はブロックのオブジェクトです。処理を塊としてメソッドに渡すことが
できます。Arrayクラスはあまり使わないと思われるためeach以外の組み込みのメソッドは特に用意していません。

Arrayの値の表現は以下です。

> &gt; a:Array&lt;Integer&gt; = array { 1, 2, 3 }<br>
> 3 length array of Integer<br>
> &gt; a.each(lambda(n:Integer) { n.println(); });<br>
> 1<br>
> 2<br>
> 3<br>

Arrayクラスの仲間にEqualableArray, SortableArrayがあります。EqualableArrayはequalsによって配列同士を同一の値を要素が保持しているか比較することができます。

> &gt; a:EqualableArray&lt;Integer&gt; = equalable_array { 1, 2, 3 }<br>
> array { 1,2,3 }<br>
> &gt; a.equals(equalable_array { 1, 2, 3 });<br>
> true<br>
> &gt; a.equals(equalable_array { 4, 5, 6});<br>
> false<br>

要素同士の比較のため要素にはIEqualableインターフェースが持つメソッドがある必要があります。
それ以外はEqualableArrayクラスの要素となることができません。

> interface IEqualable<br> 
> {<br>
> 　　def equlas(right:Self): bool;<br>
> 　　def toString(): String;<br>
> }<br>

インターフェースとは後述もしますが、インターフェースが定義するメソッドを持つクラスはインターフェースに代入することができます。つまり、この場合EqualableArrayの要素はequalsとtoStringメソッドを持つ必要があります。Selfという型はそのクラス自身のクラスを表します。
つまり、EqualableArrayの要素になるためには以下のようにクラスを定義します。

> class EqualableArrayElementClass<br>
> {<br>
> 　　value:int;<br>
> 　　def initialize(value:int) {<br>
> 　　　　self.value = value;<br>
> 　　}<br>
> 　　def equals(right:EqualableArrayElementClass):bool {<br>
> 　　　　return self.value == right.value;<br>
> 　　}<br>
> 　　def toString(): String {<br>
> 　　　　return self.value.toString<br>
> 　　}<br>
> }<br>

このクラスはIEqualableに代入することができるので、EqualableArray&lt;EqualableArraryElementClass&gt;というコレクションを作ることができます。

SortableArrayはソートすることができます。ソートにはquick sortが行われています。

> &gt; a:SortableArray&lt;Integer&gt; = sortable_array { 4, 3, 5, 1, 2 }<br>
> array {4, 3, 5, 1, 2}<br>
> &gt; a.sort();<br>
> array {1, 2, 3, 4, 5}<br>

SortableArrayの要素になるためには

> interface ISortable<br>
> {<br>
> 　　def equals(right:Self): bool;<br>
> 　　def toString():String;<br>
> 　　def compare(item:Self): int;<br>
> }<br>

ISortableインターフェースを実装する必要があります。compareは例えばInteger型なら以下のように定義されています。

> def compare(right:Integer): int {<br>
> 　　if(self.value &lt; right.value) {<br>
> 　　　　return -1;<br>
> 　　}<br>
> 　　elif(self.value == right.value) {<br>
> 　　　　return 0;<br>
> 　　}<br>
> 　　else {<br>
> 　　　　return 1;<br>
> 　　}<br>
> }<br>

compareは要素同士を比較して左辺値が右辺値より小さいときは-1、大きいときは1、等しいときは0を返すメソッドです。このメソッドとtoString, equalsを実装するとsortable_arrayの要素となることができます。

Arrayは単なる配列のラッパークラスなので配列長さを変えたりすることはできません。(要素の追加や削除はない)
次のListクラスが可変長（サイズの変えられる）のコンテナライブラリとして使うことが多いはずです。

> &gt; a:List&lt;Integer&gt; = new List&lt;Integer&gt;();<br>
> Null list<br>
> &gt; a.add(1);<br>
> 1 length list of Integer<br>
> &gt; a.add(2);<br>
> 2 length list of Integer<br>
> &gt; a.add(3);<br>
> 3 length list of Integer<br>
> &gt; a.each(lambda(item:Integer) { item.println() });<br>
> 1<br>
> 2<br>
> 3<br>
> 3 length list of Integer<br>

addメソッドによってリストに要素を追加することができます。1や2などプリミティブ型の値を引数として渡していますがInteger型にboxingされてListに渡されています。プリミティブ型自体はListの要素になることはできません。<br>
リストの値の表現は以下のように書きます。

> &gt; a:List&lt;Integer&gt; = list { 1,2,3 }<br>
> &gt; a.each(lambda(item:Integer) { item.println() });<br>
> 1<br>
> 2<br>
> 3<br>
> 3 length list of Integer<br>

insertで間に要素を入れることができます。

> &gt; a.insert(1, 10);<br>
> 4 length list of Integer<br>
> &gt; a.each(lambda(item:Integer) { item.println() });<br>
> 1<br>
> 10<br>
> 2<br>
> 3<br>
> 4 length list of Integer<br>

insertの第一引数は負数もとることができます。-1が末尾です。

> &gt; a.insert(-1, 7);<br>
> 5 length list of Integer<br>
> &gt; a.each(lambda(item:Integer) { item.println() });<br>
> 1<br>
> 10<br>
> 2<br>
> 3<br>
> 7<br>
> 5 length list of Integer<br>

eachは先頭からですがeachReverseは末尾から先頭までブロックを実行します。

> &gt; a.eachReverse(lambda(item:Integer) { item.println() });<br>
> 7<br>
> 3<br>
> 2<br>
> 10<br>
> 1<br>
> 5 length list of Integer<br>

replaceで要素を置き換えることができます。

> &gt; a.replace(0,2);<br>
5 length list of Integer<br>
> &gt; a.each(lambda(item:Integer) { item.println() });<br>
> 2<br>
> 10<br>
> 3<br>
> 7<br>
> 5 length of Integer<br>

mapで各要素の値をブロックによって変えて新たなリストを作ることができます。

> &gt; b:List&lt;String&gt; = a.map(lambda(item:Integer):Anonymous { return item.toString(); })<br>
> 5 length of Integer<br>
> &gt; b.each(lambda(item:String) { item.println(); });<br>
> 2<br>
> 10<br>
> 2<br>
> 3<br>
> 7<br>
> 5 length list of String<br>

Anonymousクラスはどんな型のクラスも代入することができるクラスです。型チェックをしません。この場合item.toString()で文字列型が返されてますが、lambdaの戻り値の型はAnonymousなので型チェックせずにコンパイルが通ります。mapによってすべての要素が文字列になり、b:List&lt;String&gt;に代入されています。

(2017/10/31に追記)<br>
ーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーー<br>
後からの変更ですがmapの定義が変わったので、型チェックが行えるようなりました。以下はコンパイルが通ります。

> a:List&lt;String&gt; = list { 1, 2, 3 }.map() {|n:Integer| reutrn n.toString() }<br>

まあ、これが通って当たり前ですね。KotlinのList.mpaの定義を参考にしてます。内部的にはmethod genericsが使われています。詳しくはContainer.clcのList.mapの定義を見てください。<br>
ーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーー<br>

selectは各要素である条件を満たすものを選んで新たなリストを作ります。

> &gt; c:List&lt;Integer&gt; = a.select(lambda(item:Integer):bool { return item > 5; });<br>
> 2 length list of Integer<br>
> &gt; c.each(lambda(item:Integer) { item.println(); });<br>
> 10<br>
> 7<br>
> 2 length list of Integer<br>

この場合は5より大きな数値が選ばれています。itemはInteger型ですが演算子>の対象になるとunboxingされてint型となるので演算子の対象にすることができます。

subListは部分リストを作ります。

> &gt; a.subList(1,3).each(lambda(item:Integer) { item.println(); });<br>
> 10<br>
> 2<br>
> 2 length list of Integer<br>

第二引数のインデックス自身は含みません。

reverseはリストを反転します。

> &gt; a.reverse().each(lambda(item:Integer) { item.println(); });<br>
> 7<br>
> 3<br>
> 2<br>
> 10<br>
> 2<br>
> 5 length list of Integer<br>

リストにはArrayと同じくEqualableListとSortableListがあります。EqualableListはIEqualableインターフェースを実装していれば、要素にすることができます。SortableListはISortableです。

EqualableListはリスト同士を比較して等しいか等しくないかを判定することができます。

> &gt; a:EqualableList&lt;Integer&gt; = equalable_list { 1,2,3 };<br>
> list {1,2,3}<br>
> &gt; a.equals(equalable_list { 1, 2, 3});<br>
> true<br>

SortableListはソートすることができます。マージソートしています。

> &gt; a:SortableList&lt;Integer&gt; = sortable_list { 4,5,1,3,2 };<br>
> list {4,5,1,3,2}<br>
> &gt; a.sort();<br>
> list {1,2,3,4,5}<br>

次はHashにいきたいと思います。Hashは他の言語ではMapとも呼ばれて、キーとして使う、あるオブジェクトに対応した、アイテムとなるオブジェクトに素早くアクセスすることがでます。以下の例を見たほうが早いでしょう。

> &gt; a:Hash&lt;String, Integer&gt; = new Hash&lt;String, Integer&gt;();<br>
> hash {}<br>
> &gt; a.put("Daisuke", 38);<br>
> hash {Daisuke:38}<br>
> &gt; a.put("Yuka", 38);<br>
> hash {Daisuke:38,Yuka:38}<br>
> &gt; a.get("Daisuke")<br>
> 38<br>
> &gt; a.get("Yuka");<br>
> 38<br>

putでキーとアイテムをペアでaに入れています。第一引数がキーで第二引数がアイテムです。getによってキーからアイテムを得ています。
逆にアイテムからキーを得る場合はgetKeyを使います。

> &gt; a.getKey(38)<br>
> Daisuke<br>

DaisukeもYukaもアイテムの値が同じなのでDaisukeかYukaかどちらかが得られます。
値の表現は以下です。

> &gt; b:Hash&lt;String, Integer&gt; = hash { "Daisuke":38, "Yuka":38 };<br>
> hash {Yuka:38,Daisuke:38}<br>
> &gt; b.get("Daisuke");<br>
> 38<br>

ハッシュには入れた順番と格納されている順番は無関係です。全部の要素にアクセスするeachは格納されている順番とは全然関係なくアクセスされます。

> &gt; a.each(lambda(key:String, item:Integer) { printf("name %s age %d\n", array { key, item }); }<br>
> name Yuka age 38<br>
> name Daisuke age 38<br>
> hash {Yuka:38,Daisuke:38}<br>

これを防ぐにはListと組み合わせて順番を格納するクラスを作るしかないです。CloverはListもHashもC言語で書かれていなくてClover自身で記述されているので、そのようなクラスをユーザーが作ることも可能です。もしくはCloverはopen classなのでHashにListを格納して、そのようなクラスを作ることも可能でしょう。<br>

Hashにも実装されていないといけないインターフェースがあります。
HashのGenericsの第一引数のクラスのインターフェースはIHashKeyで以下のメソッドが実装されている必要があります。

> integerface IHashKey<br>
> {<br>
> 　　def getHashKey(): uint;<br>
> 　　def equals(right:Self): bool;<br>
> 　　def toString(): String;<br>
> }<br>

equalsやtoStringはISortableでも出てきたので説明は不要だと思うのでgetHashKeyの説明をしたいと思います。getHashKeyとはキーとなるオブジェクト固有の数値を返すものです。ハッシュ値と呼ばれます。例えばStringクラスなら以下のように定義されています。

> def getHashKey(): uint {<br>
> 　　key:uint = 0;<br>
> 　　for(i:int = 0; i&lt;self.len; i++) {<br>
> 　　　　key += self.buffer[i].to_uint;<br>
> 　　}<br>
><br>
> 　　return key;<br>
> }<br>

これは簡単に言うとStringのすべての文字をto_uintによって数値に変換して合計したものを返しています。to_uintは型変換用のスペシャルフィールドでプリミティブ型にはメソッドがありませんが、型変換用にスペシャルフィールドはあります。メソッドのようなものです。ハッシュ値は衝突しても（同じ値を返しても）特に問題はありませんが、衝突するとハッシュの値にアクセスするgetなどが少し遅くなります。できるだけ固有の値を返してください。<br>

HashのGenericsの第二引数はIEqualableで前述したとおりにequalsとtoStringメソッドがあればOKです。<br>

Hashには以下のようなメソッドもあります。

> &gt; a := hash { "Daisuke":38, "Yuka":38, "Kuniko":34, "Tomoaki":35 };<br>
> hash {Tomoaki:35,Yuka:38,Daisuke:38,Kuniko:34}<br>
> &gt; a.length();<br>
> 4<br>

length()はハッシュのキーとアイテムのペアの数を返します。
a := hashという記述はCloverは変数の宣言時に型名は省略できるのでこのように記述できます。

> &gt; a.equals(hash {"Daisuke":38});<br>
> false<br>
> &gt; a.equals(hash {"Tomoaki":35, "Daisuke":38, "Kuniko":34, "Yuka":38 });<br>
> true<br>

equalsは格納されているアイテムとキーが一致すればtrueを返します。ハッシュは順不同なので順番は関係がありません。<br>

次にTupleに移りたいと思います。Tupleも例を見ていただいたほうが早いでしょう。

> &gt; a:Tuple3&lt;String, Integer, String&gt; = tuple { "Daisuke", 38, "Kameoka" }<br> 
> tuple {Daisuke,38,Kameoka}<br>
> &gt; a.value1<br>
> Daisuke<br>
> &gt; a.value2<br>
> 38<br>
> &gt; a.value3<br>
> Kameoka<br>

Tupleのクラス名はGenericsの引数の数を明示しないといけません。例えば引数が1個ならTuple1, 2個ならTuple2, 3個ならTuple3です。一つ目の値にアクセスするためにはvalue1というフィールドにアクセスしてください。２つ目はvalue2です。<br>

以下のメソッドがあります。

> &gt; a := tuple { "Daisuke", 38, "Kameoka" };<br>
> tuple {Daisuke,38,kameoka}<br>
> &gt; a.equals{tuple {"Daisuke", 38, "Kyoto" };<br>
> false<br>
> &gt; a.equals{tuple {"Daisuke", 38, "Kameoka" };<br>
> true<br>

equalsで値が同一か比較することができます。TupleのGenericsで実装しておかないといけないインターフェースはIEqualableです。equlasとtoStringが実装されている必要があります。

> interface IEqualable<br> 
> {<br>
> 　　def equlas(right:Self): bool;<br>
> 　　def toString(): String;<br>
> }<br>

以上でコレクションは終わりです。

後からの追加ですがsortable_list{1,2,3}はslist{1,2,3}, equalable_list{1,2,3}はelist{1,2,3},sortalbe_array{1,2,3}はsarray{1,2,3}, equalable_array{1,2,3}はearray{1,2,3}と省略して宣言することができます。
