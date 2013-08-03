## Introduction

In contrast to other frameworks, programming based on XMLNuke produces only XML, JSON or RDF natively. This process is very much similar to a service-oriented programming. You can consume this data via an AJAX call, or a mobile application can transform them through a view based on XSL using using XMLNuke.

XSL documents are by nature very difficult to understand and produce. However using XMLNuke can facilitate this process by creating code snippets just called "snippets". Will detail more on this below.

## Creating a XSLT document

The basic XSL document structure is the following:

![XSL Structure](https://raw.github.com/byjg/xmlnuke/master/xmlnuke-common/imgs/docs/xsl_01.png)

Note that the blocks 1 and 3 are the header and the tail of the document. In every XSL template these two blocks have few changes. The block number 2 is reserved for your layout based on HTML. Just create your HTML using or not a WYSIWYG tool and put in this space. It is important to note that XSL document are very strict and you have to take in your mind some details when you write your XSL: 

##### Close your tags

If you do not close a tag, e.g: &lt;a&gt; and &lt;/a&gt; the XSL document will not be parsed raising an error. Some tags are empty like &lt;br&gt; and your have to close them, e.g.: &lt;br&gt; to &lt;br/&gt;. The final slash indicates that this tag is empty. Below the common tags are usually not closed in HTML and you have to close in XSL:

```
* <br> change to <br />
* <img src=""> change to <img src="" />
* <input ...> change to <input .... />
* <hr> change to <hr />
* <meta ...> change to <meta ... />
```

##### The char '&' and HTML Entities

In XSL the '&' char have a special meaning. You have to remember to change all & to &amp; in your code;

HTML Entities is another issue in XSL. HTML entities are the char '&', a text and the char ';' at the end, e.g. &amp;copy; and &amp;nbsp;. By Default, XSL does not recognize any textual html entity, only the &lt; (<) and the &gt; (>). All others will cause an error. To avoid this you can use the HEXADECIMAL form. 

##### Two or more spaces and break line are not considerated

Writing

```
This is a text
```

and

```
This        is  a 
text
```

will output the same text. 

## What is "snippets" in a XMLNUke XSL Template?

It is much easier to work with a piece of code instead to work with the entire code. Using the XMLNuke we can remove parts of the code and save it in another file. These pieces of code usually has a meaning or are associated with a particular object produced within the XMLNuke.

Some candidates to be a "snippet":

* The menu page;
* The content block;
* The list of products in a shop in e-Commerce

Once I strip off the source code, I have to create a reference to it. This reference is the tag &lt;xmlnuke- followed by the name of the snippet:

````
<xmlnuke-menucss/>
<xmlnuke-blockcentercss />
<xmlnuke-blockleftcss />
<xmlnuke-blockrightcss />
<xmlnuke-htmlbody />
````

...and so on. 

You have to save the code in a file called: snippet_menucss.inc, snippet_blockcentercss, etc.

These snippets may be located in two folders:

* data/shared/snippet
* data/sites/YOURSITE/snippet

The location that is within your site always has priority and overwrites any definition in "data/shared". Because of this, it is advisable to copy the snippets that will be modified to the folder on your site.
Another important piece of information: The Snippets created within space number 2 (in the previous figure) are called [XSL Structural Snippets](https://github.com/byjg/xmlnuke/wiki/XSL-Structural-Snippets) and the snippets created in space number 3 are called Snippets of Xml Objects or [https://github.com/byjg/xmlnuke/wiki/XSL-Templates-Snippets](XSL Template Snippets)