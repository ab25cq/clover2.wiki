# regexクラス

正規表現のプリミティブ型です。正規表現はString型でしか使わないためString型と一緒に解説します。正規表現とは文字列処理に使うもので、以下のようなものがあります。

メタ文字

> \\A	文字列先頭<br>
> \\Z	文字列末尾<br>
> \\b	単語境界<br>
> \\B	単語境界以外<br>
> \\w	英数字と '_'(アンダースコア)<br>
> \\W	英数字と '_'(アンダースコア)以外<br>
> \\s	空白文字 ( ' '(スペース), '\t', '\n', '\r' )<br>
> \\S	空白文字以外<br>
> \\d	数字 (0...9)<br>
> \\D	数字以外<br>
> \\t	タブ文字<br>
> \\n	改行文字 (\0x0d)<br>
> \\r	復帰文字 (\0x0a)<br>
> \\xHH	2桁の16進数(HH)で指定される文字コード<br>

例えば\\dは1から9を全部を表します。例えば9999は\\d\\d\\d\\dにマッチします。

> ^	行頭<br>
> $	行末<br>
> \b	単語の区切り<br>
> \B	単語の区切り以外<br>

例えば^\\dは行頭に来る数値だけにマッチします。

> {n,m}	n回以上、m回以下の繰り返し<br>
> {n,}	n回以上の繰り返し<br>
> {n}	n回の繰り返し<br>
> \*	0回以上の繰り返し ({0,}に同じ)<br>
> \+	1回以上の繰り返し ({1,}に同じ)<br>
> \?	0または1回の繰り返し ({0,1}に同じ)<br>

例えばba+はbaaやbaa, baaaaaにマッチます。ba{1,2}だとbaとbaaのみです。

> [a-z]	'a' から 'z' までの英小文字のどれかにマッチ<br>
> [A-Z]	'A' から 'Z' までの英小文字のどれかにマッチ<br>
> [a-zA-Z]	英小文字または英大文字のいずれかにマッチ<br>
> [0-9]	'0' から '9' までのいずれかの数字にマッチ<br>
> [a-zA-Z0-9]	数字または英文字のいずれかにマッチ<br>
> [\]\-]	] または - にマッチ<br>

例えば[a-zA-Z]+だと英単語にマッチします。

> (strings)	strings が一つのグループ<br>
> (str1| str2 )	str1またはstr2 にマッチ<br>

Clover2の正規表現はpcreを使っているのでperl5と互換性があります。ここでは以上にしておきます。詳しくは他のページに解説を譲ります。

次にString型で正規表現を使っているメソッドを解説します。

String.matchは文字列が正規表現にマッチするかどうかbool値で戻り値を返します。trueだとマッチしたということを表し、falseだとマッチしなかったと表します。

> &gt; "ABC".match(/\\d/)<br>
> false<br>
> &gt; "ABC".match(/^A/)<br>
> true<br>

正規表現は/.../と表現します。"ABC"は数値でないため\\dにはマッチしません。そのためfalseが返っています。ABCは行頭にAが来ているため^Aにはマッチします。そのためtrueが返っています。グループ化文字列を取りたい場合は以下の様にします。グループ化文字列とはマッチした正規表現で()で囲んだ部分の文字列を言います。

> &gt; group_strings := new EqualableList&lt;String&gt;();<br>
> list {}<br>
> &gt; "ABCABCABC".match(/^A(..)/, group_strings);<br>
> true<br>
> &gt; group_strings<br>
> list {BC}<br>

/^A(..)/でAの次に来る任意の２文字はBCなのでgroup_stringsにBCが入っています。

String.subは文字列を変換するメソッドで以下の様に使います。

> &gt; "ABCABCABC".sub(/^A/, "B")<br>
> BBCABCABC<br>

/^A/で行頭のAを表します。それを"B"に変換しています。グループ化した文字列を得たい場合は以下の様にしてください。

> &gt; group_strings = new EqualableList&lt;String&gt;();<br>
> list {}<br>
> &gt; "ABCABCABC".sub(/A(..)/g, "B", group_strings);<br>
> BBB<br>
> &gt; group_strings<br>
> list {BC,BC,BC}<br>

/A(..)/はAで始まり任意の一文字が二つものという意味です。/A(..)/の後にgがついていますが、gがついていると１回マッチすると処理を終わるのではなく、マッチが終わるまで何回も繰り返します。
(..)の()はグループ化でこの場合group_stringsに入れたい文字列を指定します。/A(..)/でABCがマッチしているのでBCが3個group_stringsに入っています。

gなどの正規表現のオプションには以下があります。

> m  複数行モード - ^ と $ が内部的な行にマッチします<br>
> i  大小文字の違いを無視します<br>
> s dotall<br>
> A anchored<br>
> D dollar_endonly<br>
> U ungreedy<br>
> x  読みやすさの拡張 - 空白やコメントを自由に置けます<br>
> g  グローバル - マッチするものすべて<br>

詳しくはpcreのマニュアルを見てください。作者もgとiとm以外はあまりわかっていません、、、、。

subにはlambda式もとることができます。

> &gt; "ABCABCABC".sub(/A(.)(.)/g, lambda(match_string:String, group_strings:EqualableList&lt;String&gt;):String {<br>
>     return "A".append(group_strings.join("+"));<br>
> })<br>
> AB+CAB+CAB+C<br>

/A(.)(.)/gとしているため、この正規表現にマッチするごとにlambda式が実行されます。lambda式の戻り値が変換結果です。引数はこの場合match_stringにABCというマッチした文字列全体が、group_stringsに{B,C}が入っています。group_strings.join("+")でB+Cが返されるため、"A".append(group_strings.join("+"))でAB+Cがlambda式の戻り値です。この文字列を変換結果にしてA(.)(.)にマッチする文字列が変換されます。

次にString.scanを解説します。String.scanは文字列から任意の文字列を取り出すメソッドです。例を見ていただいたほうが早いです。

> &gt; "ABC".scan(/./)<br>
> list {A,B,C}<br>

scan(/./)によって一文字ずつ文字がとられてlistになっています。/./は任意の一文字を表すためです。scanはgをつけなくても正規表現のマッチを繰り返します。もう一つ例を見てみましょう。

> &gt; "ABC123ABC345".scan(/\\d\\d\\d/)<br>
> list {123,345}<br>

scan(/\d\d\d/)によって数値３桁を取り出すことができます。lambda式を取ることもできます。

> &gt; "ABC123ABC345".scan(/\\d\\d\\d/, lambda(match_string:String, group_strings:EqualableList&lt;String&gt;>): String {<br>
> 　　return match_string.scan(/./).join("+");<br>
> });<br>
> list {1+2+3,3+4+5}<br>

lambda式の戻り値がscanの戻り値のListの要素一つ一つになります。group_strings:EqualableList&lt;String&gt;は()で囲った部分の正規表現がある場合、()内にマッチした文字列がはいります。(グループ化といいます）

次にString.splitの解説に移ります。String.splitは文字列を区切り文字列で分けることができるメソッドでちょうどscanの逆だと考えることもできます。例を見てみましょう。

> &gt; "ABC\nDEF\nGHI\n".split(/\\n/);<br>
> list {ABC,DEF,GHI}<br>

この場合改行文字でsplitしているためテキストの各行を取ることができます。もう少し例を見ましょう。

> &gt; "ABC,DEF,GHI\nJKL,MNO,PQR\nSTU".split(/,|\\n/);<br>
> list {ABC,DEF,GHI,JKL,MNO,PQR}<br>

カンマ区切りで各行に英単語がありますが、英単語だけ取り出しています。/,|\\n/は,と改行文字が区切りのためです。

splitにもlambda式を取ることができます。

> &gt; "ABC,DEF,GHI".split(/,/, lambda(match_string:String):String {<br>
> 　　return match_string.chars(0).toString();<br>
> });<br>
> list {A,D,G}<br>

match_stringにマッチした文字列が入っているため、その先頭の文字をchars(0)で取って返しています。lambda式の戻り値がsplit自体の戻り値の要素の一つになります。

次にindexOfの解説に行きたいと思います。indexOfはマッチする文字列のオフセット(先頭からのインデックス）を返します。見つからなかった場合は-1を返します。

> &gt; "ABC123".indexOf(/\\d\\d\\d/)<br>
> 3<br>
> &gt; "ABC".indexOf(\\d\\d\\d)<br>
> -1<br>

indexOf()の戻り値が-1かどうかを判定すれば、ある部分文字列が文字列に含まれるかどうかを判定することができます。

以上です。
