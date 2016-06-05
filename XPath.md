# XPath 1.0

### XPathの記法 (location step)

  XPathはlocation stepと呼ばれる記法によってXMLの一部を

  参照する際に使用する直列表記法である。

  基本は以下の様に表記する。

     **_axis_::_prefix_:_node_[_predicate_]**

  axisはノード軸、prefix:nodeの部分をノードテスト、predicateは述部と呼ばれ、

  述部にはノードを選択するためのlocation stepを同様に書くことで、ノードの

  絞り込み（限定条件）ができる。

### AXIS（ノード軸）

  **ancestor::** 祖先ノード

  **parent::** (**..**) 親ノード

  **self::** (**.**) 自ノード

  **child::** 子ノード

  **descendant::** 子孫ノード

### node test（ノードテスト）

  **_axis_::*　**　要素ノードリスト

  **_axis_::node()** ノードリスト

  **attribute::node()** (**@*　**) 属性ノードリスト

  **namespace::node()** 名前空間ノードリスト

  **_axis_::text()** テキストノード

  **_axis_::comment()** コメントノード

  **_axis_::processing-instruction()** 処理命令ノード
