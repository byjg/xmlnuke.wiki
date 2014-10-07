# Adding class to a static Xml

XMLNuke can read static Xml like this:

```
http://<yourhost>/xmlnuke.php?xml=home
```

But you can add some dynamic info to the Xml. You have to add to your root node the following attributes:

## Add a instance of object

```xml
<?xml version="1.0"?>
<page xmlobject="FullnameSpace(param1, param2, param3, param4)">
   (...)
</page>
```

The node attribute `xmlobject` will instance an object of the fullnamespace name and add it to the node <page>

## Force a XSL

```xml
<?xml version="1.0"?>
<page xsl="blank">
   (...)
</page>
```


