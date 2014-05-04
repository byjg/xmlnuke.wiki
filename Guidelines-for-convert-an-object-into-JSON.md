**Before read this article read [Object conversion into XML](/byjg/xmlnuke/wiki/Object-conversion-into-XML)**

XMLNuke core can convert the most of object types in XML. The core also convert the objects in JSON without modification in your code. Therefore it is important to note the conversion to JSON follow this path:

```
Object --> XML --> JSON
```

Because this there are some limitations to create JSON responses. Below you have some JSON files and how to create object to render it. 

# Case 1

```json
{
   "Client": {
      "Id": "10",
      "Name": "Testing"
   }
}
```

In XMLNuke with models

```php
namespace Wiki\Sample;

class Client extends \Xmlnuke\Core\Database\BaseModel
{
    public $Id = "";
    public $Name = "";
}

...
$client = new Client();
$client->Id = 10;
$client->Name = 'Testing';
$this->defaultXmlnukeDocument->addXmlnukeObject($client);
```

or using \stdClass

```php
$obj = new \stdClass();
$obj->Client = array( 'Id'=>10, 'Name'=>'Testing' );
$this->defaultXmlnukeDocument->addXmlnukeObject($obj);
```
or using arrays

```php
$array = array( 'Client' => array('Id'=>10, 'Name'=>'Testing') );
$this->defaultXmlnukeDocument->addXmlnukeObject( $array );
```

# Case 2

```json
{
   "Client": [ 
      {
         "Id": "10",
         "Name": "Testing"
      },
      {
         "Id": "20",
         "Name": "Other"
      }
   ]
}
```

In XMLNuke with models and using the class of case 1 (above)

```php
$client = new Client();
$client->Id = 10;
$client->Name = 'Testing';

$client2 = new Client();
$client2->Id = 20;
$client2->Name = 'Other';

$this->defaultXmlnukeDocument->addXmlnukeObject($client);
$this->defaultXmlnukeDocument->addXmlnukeObject($client2);

# Alternatively you can add an array of objects
#$this->defaultXmlnukeDocument->addXmlnukeObject(array($client, $client2));
```
*The "trick" is to have consecutive sibling node with the same name at the same level. *

**Note 1**

If you are using array inside arrays will not get the expected result.

```php
$obj = new \stdClass();
$obj->Client = array( array( 'Id'=>10, 'Name'=>'Testing' ), array( 'Id'=>20, 'Name'=>'Other' ) );
$this->defaultXmlnukeDocument->addXmlnukeObject($obj);
```

will render

```json
{
   "Client": {
      "Id": [
         "10",
         "20"
      ],
      "Name": [
         "Testing",
         "Other"
      ]
   }
}
```

# Case 3

```json
{
   "Client": [ 
      {
         "Id": "10",
         "Name": "Testing"
      }
   ]
}
```

*This is not possible with XMLNuke*

Remember: XMLNuke produces XML. XML does not have this structure explicit. XMLNuke can "understand" an array like the *case 2* if there are 2 or more sibling elements with the same name at the same level. Therefore if we have only one object XMLNuke will output always a class json like in the *case 1*

**Workaround**

The workaround is changing the client that will consume this json. For example, if your client application expects an array of a specific class you can add a few lines to fix this like the code below: 

```javascript
if (!is_array(obj.Client))
    var ClientAr = [ obj.Client ];
else
    var ClientAr = obj.Client;
```

# Case 4

```json
{
   "Id": "10",
   "Name", "Testing"
}
```

You can do this with arrays:

```php
$this->defaultXmlnukeDocument->addXmlnukeObject(array( 'Id'=>10, 'Name'=>'Testing' ));
```