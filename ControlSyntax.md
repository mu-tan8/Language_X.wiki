# 制御構文(Control Syntax)

* **変数宣言要素　var element**

  変数を宣言する要素。その変数を使う以前に宣言しなければならない。

  ルート要素直下で宣言されたものはグローバル変数、それ以外の

  ブロック要素下などで宣言されたものはプライベート変数となる。

  参照・代入は指定がない限り以後$変数名で呼びだすことができる。

  * 属性

    * **変数名　name (required)**

      値：変数名。

    * **変数型　type (required)**

      値：変数型名。

    * 初期値　value

      値：代入されるリテラル。

  * 包摂可能な子要素

    processing、package以外の要素、テキスト。

* 定数宣言要素　const element

  （未稿）

* **条件分岐要素　if element**

 * **真文要素　then element**

 * **偽文要素　else element**

* **値分岐要素　switch element**

 * **真値文要素　case element**

 * **偽値文要素　default element**

* **関数宣言要素　func element**

 * **返値要素　return element**

* **繰り返し文要素　for element**

* **条件繰り返し文要素　while element**

* **中断要素　break element**

* **再開要素　continue element**
 
