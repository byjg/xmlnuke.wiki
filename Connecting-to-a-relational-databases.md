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

#### Field dbname

This field is just an alias for the connection string. It is a good idea to abstract the details of the database from the source code. 

#### Field dbtype

This field defines the types of connection string that XMLNuke recognize. There are two:

* dsn
* literal (deprecated)

##### DSN Connection String

The connection string is look like an url. For example:

```url
DRIVER://USERNAME[:PASSWORD]@SERVER[:PORT]/DATABASE[?KEY1=VALUE1&KEY2=VALUE2&...]
```

The driver is any PDO driver available in your PHP installation. The list of all existing PDO drivers is available [here](http://www.php.net/manual/pdo.drivers.php). The driver name is the name of the PDO extension, without the 'pdo_' by default.

XMLNuke have two special drivers. One is a driver for the [SQLRelay](http://sqlrelay.sourceforge.net/). SQLRelay is a persistent database connection pooling, proxying, load balancing and query routing system for Unix and Linux. Another driver is a native implementation of the Oracle OCI8 library. This is necessary because the PDO Oracle driver still in beta stage and some platforms could not install this driver.

The driver name for SQLRelay is `sqlrelay` and the driver name for oracle native implementation is `oci8`

Another possibility is to connect to a database is file based. The DSN syntax is:

```url
DRIVER:///path[?PARAMETERS]

or

DRIVER://C:/PATH[?PARAMETERS]
```

Below some real examples:

**Connect to MySQL at server localhost and database test identified by 'root' with no password:**

```url
mysql://root@localhost/test
```

**Connect to MySQL at server localhost and database test identified by 'root' and password '1234'**

```url
mysql://root:1234@localhost/test
```

**Connect to a SQL Lite database at /data/users.sqlite **

```url
sqlite:///data/users.sqlite
```

**Connect to a SQLRelay instance 'test' at the server '192.168.1.3' identified by 'joao' and password '1234'**

```url
sqlrelay://joao:1234@192.168.1.3/test
```




This check on file `_db.anydata.xml` for the proper 

https://github.com/byjg/xmlnuke/wiki/Connecting-to-Data-Sources