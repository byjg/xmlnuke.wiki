XMLNuke is fully integrated with PHPUnit. You can run the XMLNuke unit test by using the command:

```
phpunit --configuration <xmlnukedir>/xmlnuke-php5/src/Tests/configuration.xml 
```

## Create PHP Unit test case for your project

The file 'create-php5-project.php' creates a project and setup and configuration needed to run a phpunit test. The files created are:
 * bootstrap.php
 * configuration.xml
 * Test case files

### The bootstrap.php file

This file is important for the XMLNuke projects because read the config.inc.php and make the phpunit environment read to run the test cases. A sample for bootstrap.php is:

```php
<?php
$_SERVER['SERVER_SOFTWARE'] = 'CLI';
$_SERVER['SCRIPT_NAME'] = '';
$_SERVER['QUERY_STRING'] = '';
$_SERVER['REQUEST_URI'] = '/';

define('PHPUNIT_BASE_ROOT', '../../httpdocs');

set_include_path(get_include_path() . PATH_SEPARATOR . PHPUNIT_BASE_ROOT);

if (!file_exists(PHPUNIT_BASE_ROOT . '/config.inc.php') || !file_exists(PHPUNIT_BASE_ROOT . '/xmlnuke.inc.php'))
	die("ERROR: You need configure your httpdocs paths with the config.inc.php and xmlnuke.inc.php files");

include_once('config.inc.php');
include_once('xmlnuke.inc.php');
```

Avoid to change this file.

### The configuration.xml file

This file have all common parameters to run your test cases. You can change it with your own customizations. Below a sample:

```xml
<phpunit colors="true"
	bootstrap="bootstrap.php"
	convertErrorsToExceptions="true"
	convertNoticesToExceptions="true"
	convertWarningsToExceptions="true"
	stopOnFailure="false">

	<testsuites>
		<testsuite name="MyProjectProj">
		  <directory suffix='Test.php'>MyProjectProj</directory>
		</testsuite>
	</testsuites>

</phpunit>
```

### Creating Test Cases

Create a test case for each class you want to test. Remember:
 * The test case must have the same namespace of the tested class
 * The test case file must have the suffix 'Test.php'

```php
namespace MyProjectProj\Classes;

class SampleTest extends \PHPUnit_Framework_TestCase
{

	/**
	 * @var Sample
	 */
	protected $object;

	/**
	 * Sets up the fixture, for example, opens a network connection.
	 * This method is called before a test is executed.
	 */
	protected function setUp()
	{
		$this->object = new Sample(100);
	}

	/**
	 * Tears down the fixture, for example, closes a network connection.
	 * This method is called after a test is executed.
	 */
	protected function tearDown()
	{
		
	}

	/**
	 * @covers MyProject\Classes\Sample::add
	 * @todo   Implement testAdd().
	 */
	public function testAdd()
	{
		// Remove the following lines when you implement this test.
		$this->markTestIncomplete(
				'This test has not been implemented yet.'
		);
	}
}
```