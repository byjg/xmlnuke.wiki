This is the basic [Page XSL Template](XSL-Page-in-XMLNuke):

```xslt
<?xml version="1.0" encoding="utf-8"?>
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
	<xsl:output method="xml"/>
	<xsl:template match="/">

	<html>
	...
	</html>

	</xsl:template>
	<xmlnuke-htmlbody/>
</xsl:stylesheet>
```

But, sometimes you have to define the DOCTYPE directive to be compatible with XHTML and HTML5. To do this, you can create a page using this code:

```xslt
<?xml version="1.0" encoding="utf-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">

   <xsl:output method="xml"
                omit-xml-declaration="yes"
                doctype-public="-//W3C//DTD XHTML 1.0 Transitional//EN"
                doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"
                indent="no"/>

   <xsl:template match="/">

	<html>
	...
	</html>

   </xsl:template>
   <xmlnuke-htmlbody/>
</xsl:stylesheet>
```

Enjoy.