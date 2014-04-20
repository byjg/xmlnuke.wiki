# Basics

This document will guide you to create a object model and render it using a Snippet. You will:

* Create the Model
* Add the model to the Controller
* Create a Snippet to Render It

# Create the Model

XMLNuke can work with most of  model types but XMLNuke adopted to work with a Domain Model or an Anemic Domain Model. The model can have an `stdClass`, a model with public property or a model with getter/setter methods or even an associative arrays. In this example we'll use a simple class with public properties.

```php
class Model3 extends \Lesson1\Base\BaseModel
{
	public $name;
	public $age;
	public $gender;
	public $description;
	public $date;
}
```

# Adding the Model to the Controller

Just instantiate the model, set your properties and add it to the controller document. 

```php
$block = new XmlBlockCollection("Template Block", BlockPosition::Center);
$this->defaultXmlnukeDocument->addXmlnukeObject($block);

$model = new \Lesson1\Classes\Model3();
$model->name = 'Joao Gilberto';
$model->age = '40';
$model->date = '03-01-2002';
$model->gender = 'M';
$model->description = 'XMLNuke Author';

$block->addXmlnukeObject($model);
```

If you run the page you won't see anything because there are no snippet associated with it. You can check if everything is OK running the page with the `raw=xml` or `raw=json` as you can see below:

```xml
...
<Lesson1_Classes_Model3>
   <name>Joao Gilberto</name>
   <age>40</age>
   <gender>M</gender>
   <description>XMLNuke Author</description>
   <date>03-01-2002</date>
</Lesson1_Classes_Model3>
...
```

or 

```json
...
"Lesson1_Classes_Model3": {
   "name": "Joao Gilberto",
   "age": "40",
   "gender": "M",
   "description": "XMLNuke Author",
   "date": "03-01-2002"
},
...
```

Note that the name of the node is composed with full namespace of the class `Lesson1_Classes_Model3`. You can change this behavior by adding a tag in the  comment of the class to rename it. We can change the to Model3 adding the follow lines:

```php
/**
 * @Xmlnuke:nodename Model3
 */
class Model3 extends \Lesson1\Base\BaseModel
{
	public $name;
	public $age;
	public $gender;
	public $description;
	public $date;
}
```

# Create a Snippet to Render the Model

Now we can create a Snippet to render the data like this example. 

```xsl
<xsl:template match="Model3">

	Name: <xsl:value-of select="name"/><br/>
	Age: <xsl:value-of select="age"/><br/>
	Gender: <xsl:if test="M">Male</xsl:if><xsl:if test="F">Female</xsl:if><br/>
	Date: <xsl:value-of select="age"/><br/>
	Description: <br/>
	<xsl:value-of select="description"/>
	<hr/>

</xsl:template>
```

Read [here](/byjg/xmlnuke/wiki/XSL-Page-in-XMLNuke) to learn more about XSL Templating. 

# Putting all together

* Model: https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/Classes/Model3.class.php
* Controller: https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/Modules/Sample3.class.php
* Snippet: https://github.com/byjg/xmlnuke-lesson1/blob/master/data/snippet/snippet_Model3.inc
* XSL: https://github.com/byjg/xmlnuke-lesson1/blob/master/data/xsl/page.en-us.xsl





