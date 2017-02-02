## Notes

This plugin is similar in form and functionality to the [Format](http://ckeditor.com/addon/format) plugin.

## UI Components

### Menu Button
* Label: ```Block Format```

### Menu

#### Menu items
* ```Blockquote```
* ```Code snippet```
* ```Event```
* ```Citation```
* ```--------```
* ```Remove format```
* ```--------```
* ```Help```

#### Behavior
* If the current context is already formatted as one of the menu options, that menu item should be checked and the ```Remove format``` item should be enabled. Otherwise, the ```Remove format``` item should be disabled.

#### Functionality

##### Blockquote
* use CKEditor functionality from [Blockquote](http://ckeditor.com/addon/blockquote) plugin

##### Code snippet
* use CKEditor functionality from [Code snippet](http://ckeditor.com/addon/codesnippet) plugin

##### Event
* custom block format: use a "template"
* requires custom dialog to collect information

##### Citation
* custom block format: use a "template"
* requires custom dialog to collect information
* which styles for citations?

### Resources

* [[Content Templates | http://ckeditor.com/addon/templates]]
