Value Object

## With getter and setter

```php
class Person
{
   protected $_name;

   public function getName()
   {
      return $this->_name;
   }

   public function getAddress()
   {
      return "Something";
   }
}
```

Note that when XMLNuke needs to bind this object or output it to JSON or XML, it tries to match the private property "_name" to a method "getName"/"setName". Properties with no get/set associated with it will not be used for bind or output. If you have only a method "getAddress"/"setAddress" without a private property this method will not be used. 

The XML output of this object will be:

```xml
<Person>
   <name>...</name>
</Person>
```

Note also that the output case is the same of the private property.


## With Public Property

```php
class Person
{
   public $Name;
   public $Address;
}
```

The bind or output will be based on the public property only.

The XML output of this object will be:

```xml
<Person>
   <Name>...</Name>
   <Address>...</Address>
</Person>
```

Note also that the output case is the same of the private property.

## stdClass

stdClass will follow the same rule used for public property. The difference in this case is the name of the class will not be output.

```php
$std = new \stdClass();
$std->Name = '...';
$std->Address = '...';
```

The output:

```xml
<Name>...</Name>
<Address>...</Address>
```

## Associative Arrays

Associative Arrays can be used as a value of an existing property. The key pair will be output as a child property.

```php
class Person
{
   protected $_Phones = array();

   public function addPhone($type, $number)
   {
      $this->_Phones[$type] = $number;
   }
   public function getPhones()
   {
      return $this->_Phones;
   }
}

$person = new \Person();
$person->addPhone('Home', '786-888-9999');
$person->addPhone('Work', '786-888-0000');
```

The output

```xml
<Person>
   <Phones>
      <Home>786-888-9999</Home>
      <Work>786-888-0000</Work>
   </Phones>
</Person>
```

## Rule for the root node

The root node will be the class name including the full namespace. 

```php
class SomeClass  // Without namespace
{ }
```

will output

```xml
<SomeClass></SomeClass>
```

With namespaces:

```php
namespace My\Space;

class SomeClass
{ }
```

will output

```xml
<My_Space_SomeClass></My_Space_SomeClass>
```

## Generic rules for all Value Objects

* If the property is null it will no be output, but it will used for bind;
* The same rule is valid if the property is an empty array;





