Prior the Xmlnuke 3.5 version the only way to change the Xsl used to transform the module was adding the xsl= parameter in the request. 

For example:
```
http://localhost/module=MyDomain.Module?xsl=page
```

The Xmlnuke 4.0 version it is possible to override the method getXsl() and use your own xsl page. 

Here some examples:

### Default Implementation

```php
public function getXsl()
{
   // Avoid to process standard modules with admin and exception templates
   if (($this->_context->getXsl() == "admin") || ($this->_context->getXsl() == "admin"))
   {
      $this->_context->setXsl($this->_context->get("xmlnuke.DEFAULTPAGE"));
   }
   // Default XSL (get from parameter or config)
   $xslFile = new XSLFilenameProcessor($this->_context->getXsl());

   return $xslFile;
}
```


### Force to use your own XSL

```php
public function getXsl()
{
   // Forced XSL (used only one time)
   $xslFile = new XSLFilenameProcessor("myxsl");

   return $xslFile;
}
```

### Force to use your own XSL and make it default from now

```php
public function getXsl()
{
   // Forced XSL (use it from now and then)
   $xsl = "myxsl";
   $this->_context->setXsl($xsl);
   $xslFile = new XSLFilenameProcessor($xsl);
	
   return $xslFile;
}
```


