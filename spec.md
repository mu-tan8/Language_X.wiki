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

  **(number)** -1.765432

  **(string)** 'string'

  **(variable|array:value)** $name[$index]

  **(function:value)** name($args)

### [構造構文(Construct Syntax)](ConstructSyntax)

* source element (top element)

  **&lt;source xmlns="**_scheme_://_virtualhostname_/_path_/**"&gt;**

    &lt;_otherwise-construct-elements_&gt;...&lt;/_otherwise-construct-elements_&gt;

  **&lt;/source&gt;**

* package element (top element)

  **&lt;package xmlns="**_scheme_://_virtualhostname_/_path_/**" name="**_class-name_**"&gt;**

    &lt;_otherwise-construct-elements_&gt;...&lt;/_otherwise-construct-elements_&gt;

  **&lt;/package&gt;**

### [制御構文(Control Syntax)](ControlSyntax)

* include element (empty element)

  **&lt;include src="**_x-file-path_**" /&gt;**

* var element

  **&lt;var name="**_var-name_**" type="**_var-type_**"&gt;**

    &lt;_otherwise-control-and-construct-elements_&gt;...&lt;/_otherwise-control-and-construct-elements_&gt;

  **&lt;/var&gt;**

* const element

* if element

  **&lt;if cond="**_boolean-value_**"&gt;**

    **&lt;then&gt;**...**&lt;/then&gt;**

    **&lt;else&gt;**...**&lt;/else&gt;**

  **&lt;/if&gt;**

  * then element (used only in "if element")

    **&lt;then&gt;**

      &lt;_otherwise-construct-elements_&gt;...&lt;/_otherwise-construct-elements_&gt;

    **&lt;/then&gt;**

  * else element (used only in "if element")

    **&lt;else&gt;**

      &lt;_otherwise-construct-elements_&gt;...&lt;/_otherwise-construct-elements_&gt;

    **&lt;/else&gt;**

* switch element

  **&lt;switch select="**_select-var_**"&gt;**

    **&lt;case value="**_value-1_**"&gt;**...**&lt;/case&gt;**

    **&lt;case value="**_value-2_**"&gt;**...**&lt;/case&gt;**

    **&lt;default&gt;**...**&lt;/default&gt;**

  **&lt;/switch&gt;**

  * case element (used only in "switch element")

    **&lt;case value="**_select-var-value_**"&gt;**

      &lt;_otherwise-construct-elements_&gt;...&lt;/_otherwise-construct-elements_&gt;

    **&lt;/case&gt;**

  * default element (used only in "switch element")

    **&lt;default&gt;**

      &lt;_otherwise-construct-elements_&gt;...&lt;/_otherwise-construct-elements_&gt;

    **&lt;/default&gt;**

* func element

  * return element (used only in "func element")

* for element

* while element

  * break element (used only in "for element" or "while element")

  * continue element (used only in "for element" or "while element")
 
### 演算子構文(Operator Syntax)

* assign element

  **&lt;assign set="**_var_**"&gt;**

  &lt;_otherwise-control-and-construct-elements_&gt;...&lt;/otherwise-control-and-construct-elements&gt;

  **&lt;/assign&gt;**

* value element

  **&lt;value get="**_var_|_xpath_|_x-literal_**" /&gt;**

  &lt;!-- or --&gt;

  **&lt;value&gt;**

  &lt;_otherwise-control-and-construct-elements_&gt;...&lt;/_otherwise-control-and-construct-elements_&gt;

  **&lt;/value&gt;**

* calc element

  **&lt;calc method="**_add_|_sub_|_mul_|_div_|_mod_**"&gt;**

  &lt;value&gt;_any number_&lt;/value&gt;

  &lt;value get="_num-var_" /&gt;

  &lt;calc method="_someone_"&gt;

  &lt;value&gt;_any number_&lt;/value&gt;

  &lt;value get="_num-var_" /&gt;

  &lt;/calc&gt;

  **&lt;/calc&gt;**

