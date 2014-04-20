# Basics

This example will ilustrate how to create a service and use another application to consume it. To make it we'll use the model and some concepts from the tutorial [Render a Model with an Snippet](/byjg/xmlnuke/wiki/Render-a-Model-with-an-Snippet) and the data defined in the tutorial [Creating a Basic CRUD](/byjg/xmlnuke/wiki/Creating-a-Basic-CRUD).

# Defining the struture of the service

You can create a RESTful service with XMLNuke using the methods GET, POST, UPDATE and DELETE. For this example we'll use a method GET to retrieve all clients and get one specific client. 

The `ServiceDocument` class can handle this properly by implement methods `Get`, `Put`, `Delete` and `Post` to handle it, and if you pass the parameter "ACTION" you can implement the methods `GetACTION`, `PutACTION`, `DeleteACTION` and `PostACTION`. 

For make it easier you can create a friendly route using .htaccess. We suggest you to use the following structure:

```
/api/vN/CLASS/ACTION/id
```

Where:
* vN é a versão da API
* CLASS is the name of the class. Maybe with the full namespace or only the name of the class. 
* ACTION is optional. Is anc additional action for in the class. See below. 
* The ID for get, put, post, delete an element. Optional. 

If you want to follow this structure you can use the follow .htaccess file:

```
RewriteEngine on
RewriteBase /

# /api/v1/CLASS
RewriteRule  ^api/v1/([\w\d]+)/?$  /xmlnuke.php?module=Lesson1.$1  [L]

# /api/v1/CLASS/ACTION/ID
RewriteRule  ^api/v1/([\w\d]+)/([\w\d]+)/([\w\d]*)$  /xmlnuke.php?module=Lesson1.$1&action=$2&id=$3  [L]
```

# /api/v1/Sample5/ Method 'get'

We'll have to create a ServiceDocument class and implement the method get like this:

```php
class Sample5 extends BaseService
{

	public function Get($postData, $id = "")
	{
		// It's important create a ServiceDocument instead a XmlnukeDocument
		$this->defaultXmlnukeDocument = new ServiceDocument();

		// Please, don't do it.
		// Create a DAL class that extends BaseDBAccess and put the SQL there, ok?
		$db = new DBDataSet(\Lesson1\Base\BaseDBAccess::DatabaseName());
		$iterator = $db->getIterator('select * from client');

		// Fill the result
		foreach($iterator as $singleRow)
		{
			$this->defaultXmlnukeDocument->addXmlnukeObject(new Model5($singleRow));
		}
		
		return $this->defaultXmlnukeDocument;
	}

	// Override this function you can force a DEFAULT output format without
	// have to specify the raw=json
	public function getOutputFormat()
	{
		return \Xmlnuke\Core\Enum\OutputData::Json;
	}

}
```

The result will be something like this:

```json
{
  "Model5": [
    {
      "name": "Joao",
      "age": "22",
      "date": "2014-04-20 00:00:00"
    },
    {
      "name": "Gilberto",
      "age": "50",
      "date": "2014-04-20 00:00:00"
    }
  ]
}
```

# /api/v1/Sample5/one/1 Method 'get' action 'one'

In this example we'll pass the parameter `action=one` and `id=N` to the request and because this we have to implement the method 'getOne()' to permit handle this action:

```php
public function GetOne($postData, $id = "")
{
	// Please, don't do it.
	// Create a DAL class that extends BaseDBAccess and put the SQL there, ok?
	$db = new DBDataSet(\Lesson1\Base\BaseDBAccess::DatabaseName());
	$param = array('id' => $id);
	$iterator = $db->getIterator('select * from client where id = [[id]]', $param);

	$this->defaultXmlnukeDocument->addXmlnukeObject(new Model5($iterator));

	return $this->defaultXmlnukeDocument;

}
```

# Consuming the data

What we have to do is create a page to consume this data. Something like this:

```html
<!DOCTYPE html>
<html>
	<head>
		<title>TODO supply a title</title>
		<meta charset="UTF-8">
		<meta name="viewport" content="width=device-width, initial-scale=1.0">
		<script src="//ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>

		<script>
			function handleList()
			{
				var result = $.ajax(
					{
						url: "/xmlnuke.php?module=Lesson1.Sample5",
						data: {},
						async: false
					}).responseText;

				if (result == '')
					return;

				$('#resultList').html('');
				$('#resultOne').html('');
				var resultObj = JSON.parse(result);

				var model5 = resultObj.Model5;
				if (model5 == undefined)
					return;

				$.each( model5, function( index, value ){
					$('#resultList').append('<b>' + index + '</b>: ');
					$('#resultList').append('<a href="javascript:" onclick="handleOne(' + value.id + ')">' + value.name + "</a>");
					$('#resultList').append('<br/>');
				});
			}

			function handleOne(idItem)
			{
				var result = $.ajax(
					{
						url: "/xmlnuke.php?module=Lesson1.Sample5",
						data: {action: 'one', id: idItem},
						async: false
					}).responseText;

				if (result == '')
					return;

				var resultObj = JSON.parse(result);

				var model5 = resultObj.Model5;
				if (model5 == undefined)
					return;

				$('#resultOne').html(
					'<ul>' +
					'<li>Id: ' + model5.id + '</li>' +
					'<li>Name: ' + model5.name + '</li>' +
					'<li>Age: ' + model5.age + '</li>' +
					'<li>Date: ' + model5.date + '</li>' +
					'</ul>'
				);
			}
		</script>
	</head>
	<body>
		<div>Click in the buttons bellow to process the action</div>

		<input type="button" value="List all data" onclick="handleList()" />
		<hr/>

		<div id="resultList">
			
		</div>

		<hr/>

		<div id="resultOne">

		</div>



	</body>
</html>
```

# Putting all together

* https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/Classes/Model5.class.php
* https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/Modules/Sample5.class.php
* https://github.com/byjg/xmlnuke-lesson1/blob/master/httpdocs/sample5.html
* https://github.com/byjg/xmlnuke-lesson1/blob/master/httpdocs/.htaccess
