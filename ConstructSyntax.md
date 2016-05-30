# 構造構文(Construct Syntax)

* **(element node型) ソースコード要素　processing element**

  X言語のソースコードであることを明示するルート要素。

  他のルート要素がある場合は省略可。

  * 属性

    * (String型) X言語名前空間　**xmlns (required)**

      値：X言語の名前空間URN。

  * 包摂可能な子要素

    (element node型) processing、package以外の全ての要素

  * 記述例

    <?xml version="1.0" ?>

    &lt;processing xmlns="http://mutan8.exout.net/x/"&gt;<*>...</*>&lt;/processing&gt;

* **(element node型) ライブラリコード要素　package element**

  X言語のライブラリコードであることを示すルート要素。

  * 属性

    * (String型) X言語名前空間　**xmlns (required)**

      値：X言語の名前空間URN。

    * (String型) ライブラリ名　**name (required)**

      値：重複しないライブラリ名。

  * 包摂可能な子要素

    * (element node) func elements (multiple)

  * 記述例

    <?xml version="1.0" ?>

    &lt;package xmlns="http://mutan8.exout.net/x/" name="sub"&gt;

      &lt;func name="hoge" type="void" arg="null" &gt;<*>...</*>&lt;/func&gt;

    &lt;/package&gt;

* **(element node型) インクルード要素　include element**

  他のXMLファイルを読み込む要素。

  この要素を明記した時点でXMLファイルがX言語として読み込まれ、

  必要であれば実行される。

  * 属性

    * (String型) ファイルパス　**path (required)**

      値：XMLファイルのファイルパス。

      読み込むファイルは妥当なX言語ファイルでなければならない。

  * 包摂可能な子要素

    (void型) なし（空要素）

  * 記述例

    &lt;include path="../sample.x" /&gt;