XMLNuke is a Web Development Framework focused on the Data. Programming in XMLNuke you'll never more worry about open and close PHP tags and manage spaghetti code. All of your code is fully based in objects and all code produces only data in XML or JSON, you choose.

## Getting Started

Imagine that my client ask to me to develop a simple page. In that page we have to put several titles, dates and how much day from this date until now in a box. 

If am using pure PHP I would write something like this:

```php
<?php
$list = array();

$list[] = array('Title 1', '2013-03-20');
$list[] = array('Title 2', '1974-01-26');
...
$list[] = array('Title n', '1999-12-21');

foreach ($list as $item)
{
?>
    <div class='box'>
        <span class='title'><?php echo $item[0]; ?></span>
        <span class='date'><?php echo $item[1]; ?></span>
        <span class='day'><?php 
             $date1 = new DateTime($item[1]);
             $today = new DateTime('now');
             $interval = $today->diff($date1);
             echo $interval->format('%a days'); 
        ?></span>
    </div>
<?php
}
?>
```

This is a reasonable way to write a code. But have some issues:

- HTML Code is mixed up with PHP code;
- Business logic (diff date calculation) is mixed up with the HTML. This make dificult re-use the code;
- I thought at first "how I want to show this" and then I wrote the code.

I can make this code better, like creating model classes but PHP still allowing me to do what I did before. 

XMLNuke, in turn, creates a new paradigm of programming in PHP. I do not think on "how", but "what" I want to produce. The programming XMLNuke is 100% object-oriented and read the code is much more simplified. In that scenario I do not care if the information will be in a box or not. It is important to know "what" i want: "A list of title, dates and days". 

Keeping this in mind the XMLNuke code would like this:

```php
<?php
/**
 * Very basic Title Collection
 */
class TitleCollection Extends BaseModelCollection
{ }

/**
 * Title Model
 */
class TitleItem Extends BaseModel
{
    public $Title;

    public function __construct($title, $date)
    {
        $this->Title = $title;
        $this->setDate($date);
    }

    protected $_date;
    public function getDate()
    {
        return $this->_date;
    }
    public function setDate($value)
    {
        $date1 = new DateTime($value);
        $today = new DateTime('now');
        $interval = $today->diff($date1);
        $this->_days = $interval->format('%a'); 
        $this->_date = $value;
    }

    protected $_days = 0;
    public function getDays()
    {
        return $this->_days;
    }

}

/**
 * XMLNuke Module
 */
class MyModule extends BaseModule
{

   // You have to implement this method in order to get your code
   public function CreatePage()
   {

      $list = new TitleCollection();

      $list->addItem(new TitleItem('Title 1', '2013-03-20'));
      $list->addItem(new TitleItem('Title 2', '1974-01-26'));
      //...
      $list->addItem(new TitleItem('Title n', '1999-12-21'));

      $this->defaultXmlnukeDocument = new XmlnukeDocument('', '');
      $this->defaultXmlnukeDocument->addXmlnukeObject($list);

      return $this->defaultXmlnukeDocument;
   }
}
?>
```

This code is bigger than the other one but is much more readable because the code are better divided. You have the model `TitleItem` with all business rules and the module `MyModule` that just take care to organize the information and dispatch to the output. 

Note that XMLNuke does not output HTML natively, but **XML** or **JSON**. The XML output will be:

```xml
<TitleCollection>
   <items>
      <TitleItem>
         <Title>Title 1</Title>
         <date>2013-03-20</date>
         <days>150</days>
      </TitleItem>
      <TitleItem>
         <Title>Title 2</Title>
         <date>1974-01-26</date>
         <days>14448</days>
      </TitleItem>
      <TitleItem>
         <Title>Title n</Title>
         <date>1999-12-21</date>
         <days>4988</days>
      </TitleItem>
   </items>
</TitleCollection>
```

or a JSON:

```json
{
   "TitleCollection": {
      "items": {
         "TitleItem": [
            {
               "Title": "Title 1",
               "date": "2013-03-20",
               "days": "150"
            },
            {
               "Title": "Title 2",
               "date": "1974-01-26",
               "days": "14448"
            },
            {
               "Title": "Title n",
               "date": "1999-12-21",
               "days": "4988"
            }
         ]
      }
   }
}
```

You can also use the [XMLNuke Template Engine and Snippets](https://github.com/byjg/xmlnuke/wiki/XSL-Page-in-XMLNuke) based on XSL to transform this result in XHTML or in whatever you want. A simple XSL Snippet could be:

```xslt
<xsl:template match='TitleCollection'>

   <xsl:for-each select='items/TitleItem'>
      <div class='box'>
         <span class='title'><xsl:value-of select='Title' /></span>
         <span class='date'><xsl:value-of select='date' /></span>
         <span class='day'><xsl:value-of select='days' /></span>
      </div>
   </xsl:for-each>

</xsl:template>
```

#### Benefits of this approach

You can use the same code to do a lot of things like:

* Integrate your application with another application that consumes XML
* Integrate your application with a Javascript / Ajax requests
* Change the view easily by changing the Snippet XSL
* Create A/B tests
* HTML version, mobile version and Facebook version!!!

Besides XMLNuke is tested and run on several operational systems like Windows, BSD or any Linux flavor. 