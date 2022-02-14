* **[[Home]]**
* Design principles
### Creating Components
* [[The structure of a component]]
    * [[Sending Attributes|The-structure-of-a-component#Sending-Attributes]]
    * [[Attributes for Elements|The-structure-of-a-component#Attributes-for-Elements]]
* [[Strongly typed components]]
* [[Composing components]]
    * [[The Children property|Composing-components#The-Children-property]]
* [[The low dash (\_) method (aka: element factory)|Lodash]] 
    * `_<ElementType>()`: [[Empty element|Lodash-Empty-element]]
    * `_<ElementType>(props)`: [[Element with attributes|Lodash-Element-with-attributes]]
    * `_<ElementType>(props, ...chidren)`: [[Element with attributes and children|Lodash-Element-with-attributes-and-children]]
    * `_<ElementType>(...chidren)`: [[Elements without attributes but with children|Lodash-Elements-without-attributes-but-with-children]]
    * `_(...chidren)`: [[The Fragment element (aka: spread operator)|Lodash-The-Fragment-element]]
    * [[Provide children as IEnumerable instead of params.|Lodash-Provide-Children-with-IEnumerable]]
    * [[Conditional rendering with (boolean, Element) tuples.|Lodash-Conditional-rendering-with-tuples]]
* The built-in elements
* The Text element and implicit conversions
* Element Attributes
### The Attrs record
* Data-* attributes
* Aria-* attributes
* Extending Attrs with the low dash (_) property
### Attribute helpers
* Classes
* Styles
### Unit testing your components
