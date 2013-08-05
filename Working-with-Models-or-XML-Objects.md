You can work with object models that use getters or properties. You can output this objects directly to your XML and associate a specific [XSL snippet](XSL-Templates-Snippets) to render this content. This object is called of "XML Objects". 

See an example:

person.class.php
```php
<?php
class Person
{
   protected $_name;
   protected $_country;

   public function __construct(

   public function getName()
   {
       return $this->_name;
   }

   public function getCountry()
   {
       return $this->_name;
   }

}
?>
```

In your project you can call this model and it for render inside the module like this:

```php
<?php
...
public function CreatePage()
{
   ...
   # Create and Populate the Model
   $p = new Person('Joao', 'Brazil');

   # Adding it for render
   $this->defaultXmlnukeDocument->addXmlnukeObject($p);
   ...
   return $this->defaultXmlnukeDocument;
}
...
?>
```

The XML produced will be:

```xml
<page>
   ...
   <Person>
      <Name>Joao</Name>
      <Country>Brazil</Country>
   </Person>
   ...
</page>
```

And then you can create a XSl structural snippet to render this XML:

```xslt
<xsl:template match="Person">

   <div id='someid'>
      <h3><xsl:value-of select='Name' /></h3>
      <span><xsl:value-of select='Country' /></span>
   </div>

</xsl:template>
```

## Rules to create a Model

XMLNuke doesn't care if you adopt the anemic domain model or a rich domain model. XMLNuke also do not query all properties and methods from the object. XMLNuke uses only the object properties and serializes into a XML or JSON file. See below some rules to create a Model.

##### Getter and Setter

If you use a getter/setter model you need to have a **private** or **protected** property and a get method associated to this property:

Example:

```php
<?php
class SomeClass
{
   protected $_property;
   protected $_anotherProperty;

   public function getProperty() { ... }
   public function setProperty() { ... }
}
?>
```

Note that XMLNuke will only parse the property named "PROPERTY" because it have a correlated get. Note also a specific property can be read only, write only or read/write by defining or not the get and set methods. 

##### Public property

You can use a public property directy but we do not recommend this:

```php
<?php
class SomeClass
{
   public $_property;
}
?>
```