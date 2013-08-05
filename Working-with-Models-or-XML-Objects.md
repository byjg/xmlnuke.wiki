You can work with object models that use getters or properties. You can output this objects directly to your XML and associate a specific [XSL snippet](XSL-Templates-Snippets) to render this content. Doind this we call this object the "XML Objects". 

See an example:

person.class.php
```PHP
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
```

In your project you can call 

## Rules to create a Model

XMLNuke doesn't care if you adopt the anemic domain model or a rich domain model. XMLNuke uses only the object properties and serialize into a XML or JSON file. See below some rules to create a Model.

##### Getter and Setter

If you use a getter/setter model you need to have a private property and a get method associated to this property:

Example:

```PHP
class SomeClass
{
   protected $_property
   protected $_anotherProperty

   public function getProperty() { ... }
   public function setProperty() { ... }
}
```

Note that XMLNuke will only parse the property named "PROPERTY" because it have a correlated get. Note also a specific property can be read only, write only or read/write by defining or not the get and set methods. 

##### Public property

You can use a public property directy but we do not recommend this:

```PHP
class SomeClass
{
   public $_property
}
```
