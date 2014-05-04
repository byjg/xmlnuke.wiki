The main principle of XMLNuke is that you never more will write "echo", "print" or something like in your PHP code again. Instead of this you can add a couple of objects and XML will render it to you into XML, JSON or can do a automatic transformation into HTML by using [XSL transformations](/byjg/xmlnuke/wiki/XSL-Page-in-XMLNuke). 

You can create specific XMLNuke objects that produces native XML or just create a model object and let Xmlnuke do the job for you. Below you will can understand a litte more about this process. 

# How It Works?

XMLNuke have an specific type of object called "Modules" (like a 'controller'). Inside the module you have to implement a method called "CreatePage" and add to the document one or more the objects listed here. For example: 

```php
public function CreatePage()
{
   $block = new XmlnukeBlockCollection('Title', BlockPosition::Center);
   $this->defaultXmlnukeDocument->addXmlnukeObject($block);

   $text = new XmlnukeText('OK');
   $block->addXmlnukeObject($text);

   return $this->defaultXmlnukeDocument;
}
```


# IXmlnukeDocumentObject

This was the first object created in XMLNuke for produces XML. It can create a very specific XML and allow you to do the fine tuning in the XML. With this object you have to handle DOM objects directly. 

```php
use DOMNode;
use Xmlnuke\Util\XmlUtil;

class XmlDocObjClient extends XmlnukeDocumentObject 
{
	private $_id;
	private $_name;

	public function __construct($id, $name)
	{
		$this->_id = $id;
		$this->_name = $name;
	}

	/**
	* It is mandatory implement this class
	* @param DOMNode $current
	*/
	public function generateObject($current)
	{
		$node = XmlUtil::CreateChild($current, "client");
		XmlUtil::AddAttribute($node, "id", $this->_id);

		$name = XmlUtil::CreateChild($node, "name", $this->_name);
	}
}
?>
```
produces

```xml
<client id="10">
   <name>Testing</name>
</client>
```

# Model Object

XMLNuke can render model objects directly and produces a XML based on the class definition. The name of the class will be the parent node and all public properties will be child nodes. The model can use public property or getter / setter. You can override this behavior by adding [directives in the class]() to guide how XMLNuke will render this object. 

The example below will mix public property and getter/setter. 

```php
namespace Wiki\Sample;

class Client extends \Xmlnuke\Core\Database\BaseModel
{
	public $id = "";
	protected $_name = "";

	function __construct($object = null)
	{
		parent::__construct($object);
	}

	public function getName()
	{
		return $this->_Name;
	}

	public function setName($Name)
	{
		$this->_Name = $Name;
	}
}
```

produces

```xml
<Wiki_Sample_Client>
   <id>10</id>
   <name>Testing</name>
</Wiki_Sample_Client>
```

# Associative Arrays

XMLNuke will convert each key into a node. Example:

```php
$myArray = array( 'id'=>10, 'name'=>'Testing');
```

will be:

```xml
<id>10</id>
<name>Testing</name>
```

# \stdClass

The behavior of the stdClass is the same of the array. Each property will be a node. 

```php
$class = new \stdClass();

$class->id = 10;
$class->name = 'Testing';
```

will produce:

```xml
<id>10</id>
<name>Testing</name>
```

# Non-associative arrays

There are some rules when you use a non-associative arrays. See the examples below:

**All itens are scalars inside a property**

```php
$class->property = array(10, 'A', 20);
```

render

```xml
<property>10</property>
<property>A</property>
<property>20</property>
```

**Mixed scalars and non-scalars inside a property**

```php
$class->property = array(10, 'A', 'Other'=>'Array');
```

render

```xml
<property>10</property>
<property>A</property>
<property>
   <Other>Array</Other>
</property>
```

**Associative Array Into Array**

```php
$class->property = array('Item1' => array( 10, 'Testing'), 'Item2' => array(20, 'Other'));
```

render

```xml
<property>
   <Item1>10</Item1>
   <Item1>Testing</Item1>
   <Item2>20</Item1>
   <Item2>Other</Item1>
</property>
```

**Non-Associative Array Into Array**

This is not possible inside XML because all itens need to have a node name. In this case XMLNuke will add the constant 'scalar' for workaround.

```php
$class->property = array(  array( 10, 'Testing')  );
```

render

```xml
<property>
   <scalar>10</scalar>
   <scalar>Testing</scalar>
</property>
```

# \Xmlnuke\Core\AnyDataset\IIterator

This will render the object like it is stored. 

Example:

```php
$object->property = $someObject->getIterator();
```

render

```xml
<property>
  <row>
     <field name="id">10</field>
     <field name="name">Testing</field>
  </row>
  <row>
     <field name="id">20</field>
     <field name="name">Other</field>
  </row>
</property>
```

# \Xmlnuke\Core\Locale\LanguageCollection

LanguageCollection is a XMLNuke object can store a language dictionary. Your format is look like a l10n implementation. Only the current language will be rendered. 

```xml
<l10n>
   <LANGUAGE>pt-br</LANGUAGE>
   <WORKINGAREA>Área de Trabalho</WORKINGAREA>
   <TXT_ADD>Adicionar</TXT_ADD>
   <TXT_BACK>Voltar</TXT_BACK>
   <TXT_CANCEL>Cancelar</TXT_CANCEL>
   <TXT_CHANGE>Modificar</TXT_CHANGE>
</l10n>
```