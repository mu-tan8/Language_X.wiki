# 制御構文(Control Syntax)

* **(element node型) インクルード要素　include element**

  他のXMLファイルを読み込む要素。

  この要素を明記した時点でXMLファイルがX言語として読み込まれ、

  即時実行される。

  * 属性

    * (String型) ファイルパス　**src (required)**

      値：XMLファイルのファイルパス。

      読み込むファイルは妥当なX言語ファイルでなければならない。

  * 包摂可能な子要素

    (void型) なし（空要素）

  * 記述例

        <source xmlns="http://x-language.net/x/">
          <include src="../sample.x" />
        </source>

* **(void型) 変数宣言要素　var element**

  変数を宣言する要素。その変数を使う以前に宣言しなければならない。

  ルート要素直下で宣言されたものはグローバル変数、それ以外の制御構文

  ブロック要素下などで宣言されたものはプライベート変数となる。

  参照・代入は(variable型)指定がない限り以後 $変数名 で呼びだすことができる。

  また、value、select属性値又は要素値を指定すると初期値として代入される。

  （これは初期値としてであり、本来変数への代入はassign要素を用いるべきである）

  * 属性

    * **(variable型) 変数名　name (required)**

      * 値

        * (String型) $を除いた変数名。

        * (list型) $を除いた変数名。同じ型、同じ値の変数が

          それぞれの名前で同時に宣言される。

    * **(type型) 変数型　type (required)**

      * 値

        (String型) 変数型名。以下の値を取りうる。

        代入された値は指定した型に変換される。

        値を指定される前はundefinedに相当する値が代入されている。

        * str | string

          文字列型変数として初期化する。

          未代入初期値は''（空文字列）。

          ノード値の場合はCDATA型の文字列にキャストされる。

        * int | integer

          符号付整数型変数として初期化する。

          未代入初期値は0。

          数値に変換できなければNaN値が代入される。

        * dbl | float

          符号付浮動小数点型変数として初期化する。

          未代入初期値は0.000000。

          数値に変換できなければNaN値が代入される。

        * bool | boolean

          論理値型変数として初期化する。

          何らかの値となる値若しくはtrueであればtrue値に、

          それ以外の値はfalse値にキャストされる。

        * ary | array

          配列型変数として初期化する。

          未代入初期値は全てundefined値。

        * node

          ノード型変数として初期化する。

          未代入初期値はundefined値。

          リテラル値は全てテキストノードにキャストされる。

   * (value型) 初期値　value (exclusive)

     * 値

       * (String型) 代入するx-リテラル値。

        * (list型) 代入するx-リテラル値。それぞれの値が

          配列の値として代入される。

  * (expr型) 初期値　select (exclusive)

    (value型) リテラル式を評価してその結果の値を代入する。

  * 包摂可能な子要素 (exclusive)

    (value型) source、package、var以外の要素、テキスト。

    但し、value、select属性とは排他である。

* 定数宣言要素　const element

  （未稿）

* **(element node型) 条件分岐要素　if element**

  条件式を比較し、その論理値によって実行する要素を選択する要素。

  真であれば真文要素を実行し、偽であれば偽文要素を実行する。

  * 属性

    * **(expr型) 条件式 cond (required)**

      * 値

        (boolean型) 比較するリテラル条件文。論理値にキャストされる。

  * 包摂可能な子要素 (required)

    * then element

    * else element

 * **(element node型) 真文要素　then element**

   条件分岐要素の条件式が真であった時に実行される要素。

    **親要素は必ず条件分岐要素(if element)**でなければならない。

 * **(element node型) 偽文要素　else element**

   条件分岐要素の条件式が偽であった時に実行される要素。

    **親要素は必ず条件分岐要素(if element)**でなければならない。

* **(element node型) 値分岐要素　switch element**

  式を評価し、その結果の値によって実行する要素を選択する要素。

  該当する値のある条件値文要素を実行し、該当するものがなければ不一致文要素を実行する。

  * 属性

    * **(expr型) 式 select (required)**

      * 値

        (value型) 評価するリテラル文。

  * 包摂可能な子要素 (required)

    * case element (multiple)

    * default element

 * **(element node型) 条件値文要素　case element**

    評価された式の値と条件値が一致した場合に実行される要素。

    **親要素は必ず値分岐要素(switch element)**でなければならない。

  * 属性

    * **(value型) 式 value (required)**

      * 値

        (value型) 条件となるリテラル値。

 * **(element node型) 不一致文要素　default element**

    いずれの条件値文要素にも合致しなかった場合に実行される要素。

    **親要素は必ず値分岐要素(switch element)**でなければならない。

* **(func型) 関数宣言要素　func element**

 * **(value型) 返値要素　return element**

* **(element nodes型) 繰り返し要素　for element**

  条件式を満たしている、或いは指定された値になるまでの間

  子要素を実行し続ける要素。

  * 属性 (from to step) or (do test next) (required)

    * (value型) 初期値　from

      * 値

        * (integer型) 繰り返す前の値（変数は整数値になる）

    * (value型) 範囲値　to 

      * 値

        * (integer型) 繰り返しを終える値（変数は整数値になる）

    * (integer型) 増減値　step

      * 値

        * (integer型) 繰り返している間に初期値を変動させる値（負値も可）

    * (expr型) 初回実行式　do

    * (expr型) 条件式　cond

    * (expr型) 増減式　next

  * 包摂可能な要素

    * source、package以外の要素、テキスト

    * break element

    * continue element

* **(element nodes型) 条件付き繰り返し要素　while element**

  条件式を満たしている間、子要素を実行し続ける要素。

  * 属性

    * **(expr型) 条件式　cond (required)**

      * 値

        (boolean型) 比較するリテラル条件文。論理値にキャストされる。

  * 包摂可能な要素

    * source、package以外の要素、テキスト

    * break element

    * continue element

* **(void型) 中断要素　break element**

* **(void型) 再開要素　continue element**
 