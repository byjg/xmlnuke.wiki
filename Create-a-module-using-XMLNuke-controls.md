# Basics

A XMLNuke controls (former XML Object) is a PHP class in the XMLNuke Core that render a XML data "by hand" and have a snippet associate with it. This classes execute a specific function like form control, calendar, gallery, list, etc. 

This tutorial will explore two XMLNuke controls:

* Image Gallery
* Form Collection
    * Several Editing Elements
    * Getting submitted data from Context
    * Bind submitted data into a Model
    * Processing Server side Events in the form
* Putting all together (the full source)

# Image Gallery

The first step is create a Model for store the data will be used in the Gallery. 

**file: Model1.class.php**

```php
namespace Lesson1\Classes;

class Model1
{
	public $Image;
	public $Thumb;
	public $Description;

	function __construct($Image, $Thumb, $Description)
	{
		$this->Image = $Image;
		$this->Thumb = $Thumb;
		$this->Description = $Description;
	}

}
```

Once it is created you can use to bind from a data in your database or other datasource. In this example we'll store it in a array. The XMLNuke controls that handle a image gallery is XmlMediaGallery. 

All of our code will be placed in the CreatePage method:

**file: Sample1.class.php**

```php
public function CreatePage()
{
	$myWords = $this->WordCollection();

	$this->CreateDocument("Template");

	$block = new XmlBlockCollection("Template Block", BlockPosition::Center);
	$this->defaultXmlnukeDocument->addXmlnukeObject($block);

	# Defining the Image Data
	$data = array(
		new Model1(
			"http://lorempixel.com/800/600/city/1/", 
			"http://lorempixel.com/200/150/city/1/", 
			"Description of image 1"
		),
		new Model1(
			"http://lorempixel.com/800/600/city/2/", 
			"http://lorempixel.com/200/150/city/2/", 
			"Description of image 2"
		)
	);

	# Populate the Media Gallery
	$gallery = new XmlnukeMediaGallery();
	foreach ($data as $item)
	{
		$gallery->addImage($item->Image, $item->Thumb, $item->Description);
	}

	# Add it to the XmlnukeBlock
	$block->addXmlnukeObject($gallery);

	return $this->defaultXmlnukeDocument;
}
```

# Form

If you want to create a html form with some features for editing you can use the XmlFormCollection. This object have some cool editing features to make quick and easier editing data through a html form. This example will use the Sample2.class.php

## Creating the form and input text

```php
$form = new XmlFormCollection($this->_context, "module:Lesson1.Sample2", 'Sample Form');
$block->addXmlnukeObject($form);
```

Note that when you submit this form the controller will handle the data will be "Lesson1.Sample2". Once we have a form it is possible create a several input type objects. 

### A required text box

```php
$input1 = new XmlInputTextBox('Name', 'name', '');
$input1->setRequired(true);
$form->addXmlnukeObject($input1);
```

### A range numeric field

```php
$input2 = new XmlInputTextBox('Age (between 18 and 99)', 'age', '');
$input2->setInputTextBoxType(INPUTTYPE::NUMBER);
$input2->setRange(18, 99);
$form->addXmlnukeObject($input2);
```

### A date field

```php
$input3 = new XmlInputDateTime('Registration Date', 'date', DATEFORMAT::MDY, false);
$form->addXmlnukeObject($input3);
```

### A Radio box for the gender

```php
$gender = array('M'=>'Male', 'F'=>'Female');
$list = new XmlEasyList(EasyListType::RADIOBOX, 'gender', 'Gender', $gender);
$form->addXmlnukeObject($list);
```

### A description data with HTML editing capabilities

```php
$memo = new XmlInputMemo('Description', 'description', '');
$memo->setVisualEditor(true);
$form->addXmlnukeObject($memo);
```

### Adding a submit button!

```php
$form->addXmlnukeObject(XmlInputButtons::CreateSubmitButton("Send data"));
```

## Processing the data 

This form will submit the data to it self. We need to check if have some data or don't. You can use a special method called `BaseModule::isPostback()` to check this. To get all data send through the form you can use method `Context::get($parameterName)`. 

```php
if ($this->isPostBack())
{
	$block->addXmlnukeObject('You submit the name "' . $this->_context->get('name') . '"');
}
```

## Binding the data from the form with a Model

There are another way to get the submitted data. You can bind it directly to an object model. The first step is create a model with the property name equals to form names. You can use the public property or a getter/setter model;

```php
class Model2 extends \Lesson1\Base\BaseModel
{
	protected $_name;
	
	public function getName()
	{
		return $this->_name;
	}

	public function setName($name)
	{
		$this->_name = $name;
	}

	.  .  . 
}
```

Once you have the model you can instantiate it and pass the context to it. 

```php
if ($this->isPostBack())
{
	$model = new \Lesson1\Classes\Model2($this->_context);
	$block->addXmlnukeObject('You submit the name "' . $model->getName() . '"');
}
``` 

## Handling Events

You can create a button that will submit the data to a special method that will can handle this event. 

To do this you have to:

### Add a Event Button to your form

```php
$button = new XmlInputButtons();
$button->addClickEvent('Button Event', 'Todo');
$form->addXmlnukeObject($button);
```

### Tell to the module process events

```php
$this->processEvent();
```

### Create the event

Note that the method name will be the event name defined above and the suffix _Event. 

```php
public function Todo_Event()
{
	\Xmlnuke\Util\Debug::PrintValue('AAA');
}
```


# Putting all together

**Image Gallery Example**

* https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/Classes/Model1.class.php
* https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/Modules/Sample1.class.php

**Form Example**

* https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/Classes/Model2.class.php
* https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/Modules/Sample2.class.php