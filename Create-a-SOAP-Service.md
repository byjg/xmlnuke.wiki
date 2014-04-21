The most recent XMLNuke releases can handle RESTful services easily. But you can create and handle SOAP services just creating a class. 

# Create the Class

All class must extend the class Services_Webservice (an old fork from Pear class) and implement a constructor with the following code:

```php
namespace Lesson1\SOAP;

class SampleWebservice extends \Services_Webservice
{
	/**
	 * Mandatory constructor
	 */
	public function __construct()
	{
		parent::__construct(
			// SOAP NAMESPACE
			"http://www.xmlnuke.com",

			// SOAP DESCRIPTION
			"Sample class to create a WebService using XMLNuke facilities.",

			// SOAP PARAMETERS
			array('uri' => 'http://www.xmlnuke.com', 'encoding'=>SOAP_ENCODED )
		);
	}
}
```

# Create the Web Methods

Now you can create a Web Method. All public method documented using PHP Doc became a Web Method. A Web Method is method of the class exposed to the SOAP interface. 

Examples:

Creating the SOAP Method `getStatus` that receives no parameters and returns a string

```php
/**
 * Return the Status of Service
 * @return string
 */
public function getStatus()
{
	return "Sample Is OK";
}
```

Creating the SOAP Method `getEcho` that receives a string and returns another string

```php
/**
 * Ecoes a text
 *
 * @param string $text
 * @return string
 */
public function getEcho($text)
{
	return "Your text is '$text'";
}

```
Creating the SOAP Method `getArray` that receives an integer and returns an array

```php
/**
 * Return a single array
 *
 * @param int $dimension
 * @return string[]
 */
public function getArray($dimension)
{
	$arr = array();

	for($i=0;$i<$dimension;$i++)
	{
		$arr[] = $dimension-$i;
	}

	return $arr;
}
```
Creating the SOAP Method `Sum` that receives a string and returns another string

```php
/**
 * Return sum of A plus B
 *
 * @param int $intA
 * @param int $intB
 * @return int
 */
public function Sum($intA, $intB)
{
	return ($intA + $intB);
}
```

# Calling the SOAP Service

Once it is defined you can call this method both from a SOAP Client or a client that support GET requests. The base call is:

```
http://<your-server>/webservice.php/FULL.NAME.SPACE.AND.CLASS
```

Based on the our example you can call:

```
http://<your-server>/webservice.php/Lesson1.SOAP.SampleWebService
```

Calling this URL you can see a front page with the method list. 

## Soap Client

Using any SOAP client you can add the parameter ?WSDL and you'll expose the WSDL of the class. 

```
http://<your-server>/webservice.php/Lesson1.SOAP.SampleWebService?WSDL
```

## Generic Web Client (supports GET requests, e.g. Browser)

You can calling directly without a SOAP Client. To do this you have to call the method directly by adding the parameter SVC:


```
http://<your-server>/webservice.php/Lesson1.SOAP.SampleWebService?svc=getStatus

- or - 

http://<your-server>/webservice.php/Lesson1.SOAP.SampleWebService?svc=getEcho&text=Some+Text
```

# Putting all together

* https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/SOAP/SampleWebService.class.php
