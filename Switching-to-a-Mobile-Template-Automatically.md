XMLNuke can detect automatically from witch browser and platform you are accessing it and choose the proper template. You have to enable the automatic detection by checking the properties `xmlnuke.DETECTMOBILE` and `xmlnuke.CHECKCONTENTTYPE` to true.

Once enabled, the default rules are:
* If you are accessing from a mobile platform (cell phone or table) use the template "mobile"
* Otherwise use the templated defined in "xmlnuke.DEFAULTPAGE" config parameter (usually "page")

If a mobile version is selected the "xsl" parameter at URL has no effect. You can force to use a mobile or non-mobile version by passing the parameter "xmlmobile" equals a true or false. 
