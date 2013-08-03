To understand about the XSL in XMLNuke [read here](XSL-Page-in-XMLNuke)

Template snippets are passive; in other words, they expect to be named. This behavior is different from structural snippets that define a structure. Normally, snippets are only verified when there is an "apply-template" command. It's very important that the requests for these snippets stay within the space number 3 as shown in the figure in the first chapter of this series.

The most common uses for this type of snippet is:

* To provide a template for the XML Object created by your application

## Check list for create an XSL Structural Templates

* Defines the layout for an object
* You have to use the XSL command \(xsl:template\)
* Must be called in the "block 3" (see [image](https://raw.github.com/byjg/xmlnuke/master/xmlnuke-common/imgs/docs/xsl_01.png))
* Know only the XML you want to parse
* May have or not \(xsl:apply-templates\)

## Creation Example

Imagine que você tem um objeto em sua aplicação que produz o XML para definir uma lista de pessoas. O XML produzido terá o seguinte layout: 

```
...
<!-- INFORMATION AREA -->
<blockcenter>
	<title>Template Snippets</title>
	<body>
		<people>
			<person id="1">
				<name>John Doe</name>
				<country>Brazil</country>
			</person>
			<person id="2">
				<name>Jane Doe</name>
				<country>Usa</country>
			</person>
		</people>
	</body>
</blockcenter>
...
```

Based on the example above, we can build the a template for the \(people\) and \(person\):

##### Snippet to map 'people' node

```
<xsl:template match="people">
	<div id="people"><xsl:apply-templates select="person" /></div>
</xsl:template>
```

##### Snippet to map 'person' node

```
<xsl:template match="card">
	<div id="person_{@id}" style="display: block">
		<h2><xsl:value-of select="name" /></h2>
		<span class="country">
			<xsl:value-of select="country" />
		</span>
	</div>
</xsl:template>
```

##### Remarks

These templates are not called directly. In fact it only will be called if have an "apply-templates" inside a parent node of them.
