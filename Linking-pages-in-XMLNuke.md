When working on a project in which there is no set will be accessible by the root server or through a virtual directory is important not to make absolute references to pages within your code. XMLNuke has a URI scheme able to make the correct mapping of the URL. 

This URL scheme is defined as follows: 

```
module:MODULE_NAME?param=aa
```

or

```
module:__self__?param=aa
```

This special URL can be used in:
* every HTML element inside snippet or XSL like anchor tag (a href), style reference (link href) and others;
* XMLNuke methods (e.g. Context::redirectUrl)