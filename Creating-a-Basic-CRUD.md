# Basics

You can create a basic CRUD (Create, Retrieve, Update and Delete records) with XMLNuke. You can create your CRUD module retrieving data from an Anydataset or a table from the database. In our example we'll create the CRUD from a database. 

The steps will be:
* Create the table
* Setting up the connection to the database
* Creating the CRUD

# Create the table

```
create table client
(
    id int auto_increment not null, 
    name varchar(200) not null,
    age int, 
    date datetime,
    key pkey (id)
);
```

# Setting up the connection to the database

We need to create the connection to connect to the table. Read how to do this [here](/byjg/xmlnuke/wiki/Connecting-to-a-relational-databases). 

In our example we'll use the follow connection string:

```xml
<?xml version="1.0" encoding="utf-8"?>
<anydataset>
	<row>
		<field name="dbname">lesson1</field>
		<field name="dbtype">dsn</field>
		<field name="dbconnectionstring">mysql://root@localhost/lesson1</field>
	</row>
</anydataset>
```

# Creating the CRUD

The CRUD in the XMLNuke is composed of dictionary definition of the database like this:

```php
$block = new XmlBlockCollection("Template Block", BlockPosition::Center);
$this->defaultXmlnukeDocument->addXmlnukeObject($block);

$fieldCollection = new \Xmlnuke\Core\Classes\CrudFieldCollection();

# The Field 'id' is a AUTOINC PRIMARY KEY
$field = \Xmlnuke\Core\Classes\CrudField::FactoryMinimal('id', '#', 0, true, true);
$field->dataType = \Xmlnuke\Core\Enum\INPUTTYPE::NUMBER;
$field->editable = false;
$field->key = true;
$fieldCollection->addCrudField($field);

# The Field 'name'
$field = \Xmlnuke\Core\Classes\CrudField::FactoryMinimal('name', 'Name', 40, true, true);
$field->maxLength = 200;
$fieldCollection->addCrudField($field);

# The Field 'age' is number in the range of 18 and 99
$field = \Xmlnuke\Core\Classes\CrudField::FactoryMinimal('age', 'Age', 3, true, true);
$field->dataType = \Xmlnuke\Core\Enum\INPUTTYPE::NUMBER;
$field->rangeMin = 18;
$field->rangeMax = 99;
$fieldCollection->addCrudField($field);

# The Field 'date' is datetime field
$field = \Xmlnuke\Core\Classes\CrudField::FactoryMinimal('date', 'Date', 12, true, true);
$field->dataType = \Xmlnuke\Core\Enum\INPUTTYPE::DATETIME;
$field->fieldXmlInput = \Xmlnuke\Core\Enum\XmlInputObjectType::DATETIME;
$fieldCollection->addCrudField($field);

$crud = new \Xmlnuke\Core\Classes\XmlnukeCrudDB(
	$this->_context,
	$fieldCollection,          // The dictionary defined above
	'Editing the Client',      // The title of this crud
	'module:Lesson1.Sample4',  // This module
	null,                      // Custom buttons
	'client',                  // The table
	'lesson1'                  // The connection
);

$block->addXmlnukeObject($crud);
```

# Putting all together

* https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/Modules/Sample4.class.php
* https://github.com/byjg/xmlnuke-lesson1/blob/master/db/sample4.sql