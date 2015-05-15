XMLNuke is already prepared for team development because the setup files used by the application is particular for each team member or environment (Dev, Staging or Test). The base file are dist.file. For example: 
* the config.inc.php is private for the use. The base file is config.inc-dist.php
* the _db.anydata.xml is private for the use also. The base file is _db.anydata-dist.xml

But sometimes you want to rely on a same setup for different and you do not want have to create a new setup for each new installation. 

The procedure is:

#### Setup your server do pass a environment variable to PHP

```
location ~ \.php$ {
  ; Add the follow line 
  ; change 'staging' for your environment 'test' or 'dev'
  fastcgi_param APPLICATION_ENV staging;
}
```

#### Change your BaseDBAccess.php project file

```php
class BaseDBAccess extends XmlnukeBaseDBAccess
{
	...

	public static function DatabaseName()
	{
		$appEnv = Context::getInstance()->get('APPLICATION_ENV');
		if (empty($appEnv))
		{
			throw new RuntimeException('You have to setup the APPLICATION_ENV --> fastcgi_param APPLICATION_ENV');
		}

		return "myproject_$appEnv";
	}

	...
}
```

Setup your _db.anydata-dist.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<anydataset>
	<row>
		<field name="dbname">myproject_development</field>
		<field name="dbtype">dsn</field>
		<field name="dbconnectionstring">mysql://root@localhost/myproject</field>
	</row>
	<row>
		<field name="dbname">project_staging</field>
		<field name="dbtype">dsn</field>
		<field name="dbconnectionstring">mysql://root@192.168.1.100/myproject</field>
	</row>
	<row>
		<field name="dbname">accountsystem_test</field>
		<field name="dbtype">dsn</field>
		<field name="dbconnectionstring">mysql://root@192.168.1.200/myproject</field>
	</row>
	<row>
		<field name="dbname">accountsystem_live</field>
		<field name="dbtype">dsn</field>
		<field name="dbconnectionstring">-- DO NOT COMMIT --</field>
	</row>
</anydataset>
```

