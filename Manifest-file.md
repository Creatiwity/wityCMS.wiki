# Some tips about the manifest.php file

Here is a file sample:

```
<?php defined('IN_WITY') or die('Access denied'); ?>
<?xml version="1.0" encoding="utf-8" ?>
<app>
	<!-- Application name -->
	<name>Book</name>
	
	<version>1.0.0</version>
	
	<!-- Last update date -->
	<date>27-03-2015</date>
	
	<!-- Front actions -->
	<action default="default" requires="connected">book</action>
</app>
```

## Available fields for action
### requires
* connected
* not-connected
* Custom permissions