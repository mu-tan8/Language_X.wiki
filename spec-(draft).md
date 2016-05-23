# Ｘ言語　仕様書　（策定中）
## X Language Specification (draft)

### [基本構文(Basic Statement)](Statement)

* 宣言(declare)

  <?xml version="1.0" ?>

* 要素ノード(elements node)

  &lt;element-name attribute-name="attribute-value"&gt;text node&lt;/element-name&gt;

  &lt;element-name attribute-name="attribute-value" /&gt;

* 属性ノード(attributes node)

  attribute-name="attribute-value"

* テキストノード(text node)

  <![CDATA[ text or literal ]]>

* コメントノード(comment node)

  &lt;!-- comment --&gt;

* [リテラル値(x-literal value)](x literal)

  

### 制御構文(Control Syntax)

* var element

* const element

* if element

 * then element

 * else element

* switch element

 * case element

 * default element

* func element

 * return element

* for element

* while element

 * break element

 * continue element
 
### 演算子構文(Operator Syntax)
