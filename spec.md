# Ｘ言語　仕様書　（策定中）
## X Language Specification (draft)

### [基本構文(Basic Statement)](Statement)

* **ノード(nodes)**

  基本構文を参照せよ。

* **[XPath(location step)](XPath)**

  * location-step

    _axis_::prefix:node[_predication-step_]/_location-step_

  * predication-step

    **(boolean)** _location-step_

* **[リテラル値(x-literal value)](x-literal)**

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

