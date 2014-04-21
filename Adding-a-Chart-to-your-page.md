You can add a chart to your page by adding a `ChartObject` to your module. You can add manually the data or get it from the a Data Source. 

# Setting up manually the ChartObject

```php
$block = new XmlBlockCollection("Chart Result", BlockPosition::Center);
$this->defaultXmlnukeDocument->addXmlnukeObject($block);
		
$chart = new \Xmlnuke\Core\Classes\ChartObject('Sample Chart Manually');
$chart->setChartType(\Xmlnuke\Core\Enum\ChartType::Column);
$chart->setTitleHorizontal('Title Horizontal');
$chart->setTitleVertical('Title Vertical');
//$chart->setIs3d(true);
$chart->addSerie('Year2', \Xmlnuke\Core\Enum\ChartColumnType::String, [2004, 2005, 2006, 2007]);
$chart->addSerie('Sales2', \Xmlnuke\Core\Enum\ChartColumnType::Number, [1000, 1170, 660, 1030]);
$chart->addSerie('Expenses2', \Xmlnuke\Core\Enum\ChartColumnType::Number, [400, 460, 1120, 540]);

$block->addXmlnukeObject($chart);
```

# Setting up the Chart from a DataSource

```php
$block = new XmlBlockCollection("Chart Result", BlockPosition::Center);
$this->defaultXmlnukeDocument->addXmlnukeObject($block);

$anydata = new \Xmlnuke\Core\AnyDataset\AnyDataSet();

$anydata->addField('y', 2004);
$anydata->addField('s', 1000);
$anydata->addField('e', 400);

$anydata->appendRow();
$anydata->addField('y', 2005);
$anydata->addField('s', 1170);
$anydata->addField('e', 460);

$anydata->appendRow();
$anydata->addField('y', 2006);
$anydata->addField('s', 660);
$anydata->addField('e', 1120);

$chart = new \Xmlnuke\Core\Classes\ChartObject('Sample Chart from Iterator');
$chart->setChartType(\Xmlnuke\Core\Enum\ChartType::Bar);
$chart->setTitleHorizontal('Title Horizontal');
$chart->setTitleVertical('Title Vertical');
$chart->addSeriesIterator($anydata->getIterator(),
	array(
		[ "column" => "y", "type" => \Xmlnuke\Core\Enum\ChartColumnType::String, "name" => "Ano" ],
		[ "column" => "s", "type" => \Xmlnuke\Core\Enum\ChartColumnType::Number, "name" => "Vendas" ],
		[ "column" => "e", "type" => \Xmlnuke\Core\Enum\ChartColumnType::Number, "name" => "Despesas" ],
	)
);

$block->addXmlnukeObject($chart);
```

You can use the sum of the columns instead all items just adding the parameter `true` to the `->addSeriesIterator()` method:

```php
$chart->addSeriesIterator($anydata->getIterator(),
	array(
		[ "column" => "y", "type" => \Xmlnuke\Core\Enum\ChartColumnType::String, "name" => "Ano" ],
		[ "column" => "s", "type" => \Xmlnuke\Core\Enum\ChartColumnType::Number, "name" => "Vendas" ],
		[ "column" => "e", "type" => \Xmlnuke\Core\Enum\ChartColumnType::Number, "name" => "Despesas" ],
	), true
);
```

# Create an image from the Chart

You can create a class with the method `getChartObject()` and call from the WebBrowser or a `<img>` tag:

```
<img src="/chart.php?cn=Lesson1.Classes.SampleChart" />
``` 

The code of the method `getChartObject()` is like to the examples above:

```php
/**
 *
 * @return \Xmlnuke\Core\Classes\ChartObject
 */
public function getChartObject()
{
	$chart = new \Xmlnuke\Core\Classes\ChartObject('Sample Chart Manually');
	$chart->setChartType(\Xmlnuke\Core\Enum\ChartType::Column);
	$chart->setTitleHorizontal('Title Horizontal');
	$chart->setTitleVertical('Title Vertical');
	//$chart->setIs3d(true);
	$chart->addSerie('Year2', \Xmlnuke\Core\Enum\ChartColumnType::String, [2004, 2005, 2006, 2007]);
	$chart->addSerie('Sales2', \Xmlnuke\Core\Enum\ChartColumnType::Number, [1000, 1170, 660, 1030]);
	$chart->addSerie('Expenses2', \Xmlnuke\Core\Enum\ChartColumnType::Number, [400, 460, 1120, 540]);

	return $chart;
}
```

# Chart types available

* Pie
* Donut
* Line
* Bar
* Column
* Area
* Table

# Chart Engine

XMLNuke creates a wrapper for [Google Chart Api](https://google-developers.appspot.com/chart/interactive/docs/index)

# Putting all together

* https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/Modules/Sample6.class.php
* https://github.com/byjg/xmlnuke-lesson1/blob/master/lib/Lesson1/Classes/SampleChart.class.php