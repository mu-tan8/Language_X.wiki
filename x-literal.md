# x-リテラル
x-literal value

 x-リテラルとは、X言語における値や変数などのインライン記述法である。

 主に、属性値として使われるものである。（属性によっては名前のみで参照するものもある）

 テキストノードでは、{}内にリテラルを書くと値に置き換わる。

### リテラル型

* 整数値型(integer)

  10進数負値 -4294967296

  10進数正値 4294967296

  16進数表記 0xffffffff

  8進数表記 037777777777

  2進数表記 0b11111111111111111111111111111111

* 浮動小数点数型(float)

  負小数 -9.999999

  正小数 9.999999

* 文字列型(string)

  空文字列 ''

  文字参照 '&amp;#000;'

* 論理値型(boolean)

  真値 true

  偽値 false

* その他の型

  void型虚空値 null

  void型未定義値 undefined

  非数型非数値 NaN

  配列型リスト値 (半角スペースで値を区切る)

  object型ノード値 （ノード名またはXPATH1.0）

### リテラル表記

* 変数（読出し） $変数名

* 配列（読出し） $変数名[数値]

* 関数（呼び出し） 関数名(引数)

### XPATH

* AXIS（ノード軸）

  ancestor:: 祖先ノード

  parent:: (..) 親ノード

  self:: (.) 自ノード

  child:: 子ノード

  descendant:: 子孫ノード

* node test

  _axis_::_node_ node要素ノード

  _axis_::*　要素ノードリスト

  _axis_::node() ノードリスト

  attribute::node() (@*) 属性ノードリスト

  namespace::node() 名前空間ノードリスト

  _axis_::text() テキストノード

  _axis_::comment() コメントノード

  _axis_::processing-instruction() 処理命令ノード

