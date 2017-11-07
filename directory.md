# ディレクトリクラス

ディレクトリのクラスです。Fileクラスと同じくopenしてclosedirする方法と一度にファイル名の一覧にアクセスする方法の二つあります。基本的に一度にファイル名の一覧を得る方法しか使わないと思います。

> &gt; dir:Directory = new Directory("src/");<br>
> &gt; dir.readdir();<br>
> byte.c<br>
> &gt; dir.closedir();<br>

readdir()はnullを返すまでファイル名の一覧を返し続けます。普通はwhile文でnullを返すまでループさせるでしょう。次に一覧を一回で得る方法を紹介します。

> &gt; Directory.entries("src/");<br>
> list {src/byte.c,src/exception.c,src/script_ctime.c,...,src/code.c}<br>

entriesでSortableList&lt;String&gt;型のファイル名の一覧が得られます。第一引数が対象のディレクトリです。

> &gt; Directory.glob("src/", "\*.c");<br>
> list {src/byte.c, ..., src/code.c}<br>

globはグロブにマッチするファイル名の一覧が得られます。第一引数は対象のディレクトリです。第二引数がグロブです。

> &gt; Directory.glob("\*.clc");<br>
> list {./File.clc,./Container.clc,./Fundamental.clc,./Command.clc,./String.clc,./MyOwnLibrary.clc,./x.clc}<br>

globを一つの引数で使うとカレントディレクトリでグロブにマッチするファイル名の一覧が得られます。
