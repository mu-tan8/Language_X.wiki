# 構造構文(Construct Syntax)

* **(element node型) ソースコード要素　source element**

  X言語のソースコードであることを明示するルート要素。

  他のルート要素がある場合は省略可。

  * 属性

    * (String型) X言語名前空間　**xmlns (required)**

      値：X言語の名前空間URN。

  * 包摂可能な子要素

    (element node型) source、package以外の全ての要素

  * 記述例

         <?xml version="1.0" ?>
         <source xmlns="http://x-language.net/x/"><*>...</*></source>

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
        <package xmlns="http://x-language.net/x/" name="sub"><*>...</*></package>
