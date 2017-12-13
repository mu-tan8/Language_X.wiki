# Ｘ言語　仕様書　（策定中）
## X Language Specification (draft)

### [基本構文(Basic Statement)](Statement)

* **ノード(nodes)**

  &lt;?xml version="1.0" encoding="_charset-name_"?&gt;

  &lt;!-- comment node --&gt;

  &lt;_prefix_:_root-element-name_ xmlns:_prefix_="_scheme_://_virtualhostname_/_path_/"&gt;

    &lt;_prefix_:_element-name_ /&gt;

    &lt;_prefix_:_element-name2_ _attribute-name_="_attribute-value_"&gt;

    &lt;_prefix_:_element-name3_&gt; &lt;![CDATA[ literal or text ]]&gt; &lt;/_prefix_:_element-name3_&gt;

    &lt;/_prefix_:_element-name2_&gt;

  &lt;/_prefix_:_root-element-name_&gt;

* **[XPath(location step)](XPath)**

  * location-step

    **(node:value)** _axis_::prefix:node[_predication-step_]/_location-step_

  * predication-step

    **(boolean)** _location-step_

* **[リテラル値(x-literal value)](x-literal)**

  **(number)** 1.765432

  **(string)** 'string'

  **(variable|array:value)** $name[$index]

  **(function:value)** name($args)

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

