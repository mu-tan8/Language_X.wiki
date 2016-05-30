# 構造構文(Construct Syntax)

* **ソースコード要素　processing element**

  X言語のソースコードであることを明示するルート要素。

  他のルート要素がある場合は省略可。

  * 属性

    * 名前空間　xmlns (required)

      値：言語の名前空間。

  * 包摂可能な子要素

    processing、package以外の全ての要素

* **ライブラリコード要素　package element**

  X言語のライブラリコードであることを示すルート要素。

  * 属性

    * 名前空間　xmlns (required)

      値：言語の名前空間。

    * ライブラリ名　name (required)

      値：重複しないライブラリ名。

  * 包摂可能な子要素

    func要素

* **インクルード要素　include element**

  他のXMLファイルを読み込む要素。

  この要素を明記した時点でXMLファイルがX言語として読み込まれ、

  必要であれば実行される。

  * 属性

    * ファイルパス　path (required)

      値：XMLファイルのファイルパス。

      読み込むファイルは妥当なX言語ファイルでなければならない。

  * 包摂可能な子要素

    なし（空要素）
