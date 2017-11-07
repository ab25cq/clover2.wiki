# バッファークラス

Stringクラスは文字列を表すクラスですがバッファークラスはバイト列を表すクラスです。内部的にはpointerオブジェクトにmallocしてメモリを確保しています。使い方は以下です。

> &gt; a:Buffer = new Buffer(3.to_ulong);<br>
> &gt; a.append('A'.to_byte);<br>
> &gt; a.append('B'.to_byte);<br>
> &gt; a.append('C'.to_byte);<br>
> &gt; a<br>
> ABC<br>

注意してほしいのはnull-terminatedされないことです。toString()されるときはnull-terminatedされますが、バッファは上の例だとABCのみ入っていて末尾に0は入っていません。
Bufferオブジェクトもappendできます。

> &gt; a:Buffer = new Buffer(3.to_ulong);<br>
> &gt; a.append(B"ABC");<br>
> &gt; a<br>
> ABC<br>

Bufferクラスのオブジェクト表現はB""です。Bufferクラスは大きさは決まっていなくappendされると自動的に新しくメモリが確保されます。その時reallocされるので、self.bufferのさすメモリは変わる可能性があることに注意してください。<br>
charsでoffset(先頭メモリからのインデックス)によるデータのアクセスができます。戻り値はbyteです。<br>

> &gt; a:Buffer = B"ABC";<br>
> ABC<br>
> &gt; a.chars(0)<br>
> 65<br>
> &gt; a.chars(1)<br>
> 66<br>
> &gt; a.chars(-1)<br>
> 67<br>

equalsでBufferオブジェクト同氏を比較できます。

> &gt; B"ABC".equals(B"ABC")<br>
> true<br>
> &gt; B"ABC".equals(B"DEF")<br>
> false<br>

subBufferで部分バッファがとれます。

> &gt; B"ABCDEF".subBuffer(1,3);<br>
> BC<br>
> &gt; B"ABCDEF".subBuffer(3,-1);<br>
> DEF<br>

-1は末尾を表します。<br>
