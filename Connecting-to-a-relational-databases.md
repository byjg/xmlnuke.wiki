XMLNuke provides a common class called `DBDataSet` for connect to a relational databases. An example on how to connect is defined below:

```php
<?php
$db = new DBDataSet('conn_name');
$iterator = $db->getIterator('select * from some_table');
?>
```

In this example, the `conn_name` is the alias for the connection defined in the file `_db.anydata.xml`. This XML file can store several connection strings. An example is:

```xml
<?xml version="1.0" encoding="utf-8"?>
<anydataset>
	<row>
		<field name="dbname">conn_name</field>
		<field name="dbtype">dsn</field>
		<field name="dbconnectionstring">the connection string here</field>
	</row>
</anydataset>
```

The fields available are:

* dbname
* dbtype
* dbconnectionstring


This check on file `_db.anydata.xml` for the proper 

https://github.com/byjg/xmlnuke/wiki/Connecting-to-Data-Sources