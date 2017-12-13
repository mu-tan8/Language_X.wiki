# Ｘ言語　仕様書　（策定中）
## X Language Specification (draft)

### [基本構文(Basic Statement)](Statement)

* **宣言(declare)**

  **&lt;?xml version="1.0" encoding="_charset-name_" ?&gt;**

* **処理命令ノード(processing-instruction nodes)**

  **&lt;?_processing-instruction-name_ _processing-instruction-target_ ?&gt;**

* **要素ノード(element nodes)**

  **&lt;_element-name_&gt;**_element-value_**&lt;/_element-name_&gt;**

  **&lt;element-name /&gt;**

* **名前空間ノード(namespace nodes)**

  &lt;**_prefix_**:element-name **xmlns:_prefix_="_URN_"** /&gt;

  &lt;element-name **xmlns="_URN_"** /&gt;

* **属性ノード(attribute nodes)**

  &lt;element-name **_attribute-name_="_attribute-value_"** /&gt;

* **テキストノード(text node)**

  **&lt;![CDATA[** _literal or text or others_ **]]&gt;**

* **コメントノード(comment nodes)**

  **&lt;!--** _comment_ **--&gt;**

* **[XPath(location step)](XPath)**

  * location-step

    _axis_::prefix:node[_predication-step_]/_location-step_

  * predication-step

    **(boolean)** _location-step_

* **[リテラル値(x-literal value)](x literal)**

  1.765432

  'string'

  $name[$index]

  name($args)

### [構造構文(Construct Syntax)](ConstructSyntax)

* source element

* package element

 * include element

### [制御構文(Control Syntax)](ControlSyntax)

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

 * assign element

 * value element

 * calc element

