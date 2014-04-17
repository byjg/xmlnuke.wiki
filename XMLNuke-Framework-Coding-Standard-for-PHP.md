## Scope

This document provides guidelines for code formatting and documentation to individuals and teams contributing to XMLNuke Framework. You may modify these standards or use them as you want. 

These guide is intended to be used to making changes in the XMLNuke Framework and for programming projects based on XMLNuke. 

If you use Netbeans you can download the proper config for this code convention [here](https://github.com/byjg/xmlnuke/raw/master/utils/IDE/netbeans_code_pattern.zip).

## PHP File Formatting

### General

Write any HTML element inside the XMLNuke Framework or projects using XMLNuke is strictly prohibited . XMLNuke produces XML or JSON based on the serialization of the objects. Write HTML elements or pure text using *echo*, *print*, *printf*, *print_r*, *var_dump* or similar is prohibited and may cause malfunction in the project. 

XMLNuke to not work with HTML, instead of this, you can use the XSL pages and snippets to produce your code. You have to open the ``<?php`` tag at the first line and close it in the last line. If you want you may leave it open. You cannot put more than one ``<?php`` tag inside the project.

### Identation

Indentation should consist of a tab with size 4. Spaces for identing are not allowed.

### Maximum Line Length

There are no strict limit for the line size but you can consider a limit of 140 characters;

### Line Termination

Line termination follows the Unix text file convention. Lines must end with a single linefeed (LF) character. Linefeed characters are represented as ordinal 10, or hexadecimal 0x0A.

## Naming Conventions

### Classes

Class names may only contain alphanumeric characters and underscores. Numbers are permitted in class names but are discouraged in most cases. The class name must be same name of the PHP filename. Class name uses the Camel convention, where the name have more than one word, the first letter of each new word must be capitalized. 

### Abstract Classes

In general, abstract classes follow the same conventions as classes. You may add the term "Abstract" at the end of class name. 

### Interfaces

In general, interfaces follow the same conventions as classes, with one additional rule: interface names must start with 'I' in uppercase. Example:

```php
interface IPerson
{
}
```

### Filenames

In general, only *lowercase* alphanumeric characters, numbers and underscores are permitted. These rules are strict and must be followed.

#### Class files

Need to end with ".class.php". 

#### Front controllers 

Need to end with ".php" and must be located in the root of the project. 

#### Specific config / setup files

Need to end with ".inc.php" and you need to have a "-dist.inc.php" file associated with it. This file ".inc.php" must be outside of the main repository. 

#### Anydataset files

Need to end with ".anydata.xml"

#### Snippet files

Need to be composed with the name of snippet plus "_snippet.inc" at the end. e.g. ``htmlbody_snippet.inc``

### Functions, Methods, Properties and Variables

Functions, Methods, Properties and Variables names may only contain alphanumeric characters, numbers and underscores. Functions, Methods, Properties and Variables names must always start with a lowercase letter. When a function name consists of more than one word, the first letter of each new word must be capitalized. 

Functions, Methods, Properties and Variables names should be as verbose as is practical to fully describe their purpose and behavior. In a smaller loops context you can use short variables like $i, $j and $it.

For methods or properties on objects that are declared with the "private" or "protected" modifier, the first character of the method or property name must be an underscore.  

Functions in the global scope (a.k.a "floating functions") are discouraged in most cases. Consider wrapping these functions in a static class.

### Constants

Constants may contain both alphanumeric characters and underscores. Numbers are permitted in constant names.

All letters used in a constant name must be capitalized, while all words in a constant name must be separated by underscore characters.

For example, EVENT_POST_INFORMATION is permitted but EVENT_POSTINFORMATION is not.

Constants must be defined as class members with the "const" modifier. Defining constants in the global scope with the "define" function is permitted but strongly discouraged.


## PHP Code Demarcation

PHP code must always be delimited by the full-form, standard PHP tags:

```php
<?php
 
?>
```
Short tags are never allowed. For files containing only PHP code, the closing tag must always be omitted (See General standards).

## Strings

### String Literals

When a string is literal without any variable substitutions, the apostrophe or "single quote" should always be used to demarcate the string:

```php
$someVar = 'Some String';
```

### String Literals Containing Apostrophes

When a literal string itself contains apostrophes, you can to demarcate the string with quotation marks or "double quotes".

```php
$name = "Joana D'arc";
```

This syntax is preferred over escaping apostrophes as it is much easier to read.

It is highly recommended do not to use literal strings with apostrophes inside SQL statements. Instead, prefer to use prepared statements. 

### Variable Substitution

Variable substitution is permitted using either of these forms:

```php
$message = "You can $permission with this object";

$message = "You can {$permission} with this object";
```

For consistency, this form is not permitted:

```php
$message = "You can ${permission} with this object";
```

### String Concatenation

Strings must be concatenated using the "." operator. A space must always be added before and after the "." operator to improve readability:

```php
$someStr = 'This i' . 's concatenated.';
```

It is encouraged to use variable substituiton or `sprintf` instead concatenate variables and literals. When it is necessary concatenating strings with the "." operator, it is a good practice to break the statement into multiple lines to improve readability. In these cases, each successive line should be padded with tabs such that the opening double/apostophre quote is aligned with the previous opening double quote/apostophre:

```php
$sql = 'This is a big string a it needs to be ' .
      'concatenated in a several lines ' .
      'for improve readability';
```

## Arrays

### Numerically Indexed Arrays

