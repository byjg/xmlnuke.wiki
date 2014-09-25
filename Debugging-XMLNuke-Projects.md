# Debugging XMLNUke Projects

XMLNuke offers several ways for debug your code instead using just `echo`, `print_r` or `var_dump` php functions

# Showing values

The most traditional technique of debug is print the values in the browser. There are a several options for showing values.

## Showing the current Context

The Context object is a set of functions and properties translated from your environment in a standardized way to get values.
For example, the $_GET and $_POST are inside the Context instance.

If you want to show all values in Context you use put this command inside your module:

```php
\Xmlnuke\Core\Engine\Context::getInstance()->Debug();
```

## Showing variables values

If you want debugging variables and showing your content you can use the Debug from XMLNuke:

```php
\Xmlnuke\Util\Debug::PrintValue($arg1, $arg2, ...);
```

This method knows all XMLNuke objects and can output a formatted value for better understanding.

## Log results with Log4Php

XMLNuke uses Log4Php for output or log information. There a class called `LogWrapper` for make it more convenient:

```php
$log = LogWrapper::getLogger("logger_name");
$log->trace('val');
$log->info('val');
$log->warn('val');
$log->error('val');
```

The **logger_name** is defined in the file <project>/data/anydataset/log4php.config.xml

If you want to customize it just copy the file in <xmlnuke>/xmlnuke-data/shared/anydataset/log4php.config.xml and do the proper changes.

See an example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration xmlns="http://logging.apache.org/log4php/">

	<appender name="browser" class="LoggerAppenderEcho">
		<layout class="Log4PhpCustom\Layout\LoggerLayoutHtml2">
			<!--param name="locationInfo" value="true" /-->
		</layout>
	</appender>

	<logger name="my_custom_log">
		<level value="TRACE" />
		<appender_ref ref="browser" />
	</logger>

</configuration>
```

**IMPORTANT**

Some XMLNuke objects have inside itself a Logger but is inactive. For activate this logger you have to enable it in two steps:

- Edit the config.inc.php to enable the Debug:

```php
(...)
$values['xmlnuke.DEBUG'] = true;
(...)
```

- After enabled in config the Debug only will active if you pass the 'debug=true' through get/post

**Note about Debug**

The `Debug::PrintValue` uses the Log4Php to output the info in your screen. To change where the log will be displayed just setup in your
`log4php.config.xml` the logger **`debug.output`**

