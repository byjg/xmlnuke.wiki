You can force that a specific module can require or not a SSL Access. You need to override the method module `requireSSL()` and return:

 * **\Xmlnuke\Core\Enum\SSLAccess::ForcePlain** --> Force the module to be accessed only through http://. If you try to access it from https:// will be redirected
 * **\Xmlnuke\Core\Enum\SSLAccess::ForceSSL** --> Force the module to be accessed only through https://. If you try to access it from http:// will be redirected
 * **\Xmlnuke\Core\Enum\SSLAccess::Wherever** --> Default. The module can be accessed both from http:// and https://. 

Example:

```php
public function requiresSSL()
{
	return \Xmlnuke\Core\Enum\SSLAccess::ForceSSL;
}
```
