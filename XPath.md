# XPath 1.0

### XPathの記法 (location step)

  XPathは**location step**と呼ばれる記法によってXMLの一部を

  直列的に参照する際に使用する表記法である。

  基本は以下の様に表記する。

   **_axis_::_prefix_:_node_[_predicate_]**

  _axis_はノード軸、_prefix:node_の部分をノードテスト、[_predicate_]は述部と呼ばれ、

  述部にはノードを選択するためのlocation stepを同様に書くことで、ノードの

  絞り込み（限定条件）ができる。（述部は、不要であれば使う必要はない）

  X言語ではXPathもまたx-リテラルとして使うことができる。

### AXIS（ノード軸）

  **ancestor::** 祖先ノード

  **parent::** 親ノード (**..**)

  **self::** 自ノード (**.**)

  **child::** 子ノード ()

  **descendant::** 子孫ノード

### node test（ノードテスト）

  **_axis_::*　**　要素ノードリスト

  **_axis_::node()** ノードリスト

  **attribute::node()** 属性ノードリスト (@*)

  **namespace::node()** 名前空間ノードリスト

  **_axis_::text()** テキストノード

  **_axis_::comment()** コメントノード

  **_axis_::processing-instruction()** 処理命令ノード
