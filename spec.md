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

* source element (root element)

  **&lt;source xmlns="**_scheme_://_virtualhostname_/_path_/**"&gt;**

  &lt;_other-elements_&gt;...&lt;/_other-elements_&gt;

  **&lt;/source&gt;**

* package element (root element)

  **&lt;package xmlns="**_scheme_://_virtualhostname_/_path_/**" name="**_class-name_**"&gt;**

  &lt;_other-elements_&gt;...&lt;/_other-elements_&gt;

  **&lt;/package&gt;**

  * include element

    **&lt;include path="**_x-file-path_**" /&gt;**

### [制御構文(Control Syntax)](ControlSyntax)

* var element

* const element

* if element

  * then element (if element only use element)

  * else element (if element only use element)

* switch element

  * case element (switch element only use element)

  * default element (switch element only use element)

* func element

  * return element (func element only use element)

* for element

* while element

  * break element (for or while element only use element)

  * continue element (for or while element only use element)
 
### 演算子構文(Operator Syntax)

 * assign element

 * value element

 * calc element

