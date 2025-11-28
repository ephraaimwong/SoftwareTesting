# XPath

* `/` >> Select root node (html layer)
* `.` >> Select current layer
* `./` >> Selecting within current layer and children
* `//` >> Select node using matching condition(s)
* `@<attribute-name>` >> Selects matching attribute types

```
i.e. selecting all radio inputs on the html
//input[@type = 'radio'] 
//input[@type = 'radio'][2] >> selects the 2nd element in matching list
```

* `/ AND //` can be used together

```
i.e
//div[contains(., 'click me')] >> selects the div that contains click me text within its layers (no matter how nested)
//div[contains(., 'click me')]/span/a/* >> selects any element that exists within `/div/span/a`
```

```
//div[normalize-space(.) = 'Target Text']
//div[contains(normalize-space(.), 'Target Text')]
```
* `AND, OR operations `
```
//input[@id = 'button' OR @type = 'radio'] >> either attribute conditions on the input layer
//div[@id = 'button' AND ./input[@type = 'radio']] >> <div id='button'<input type='radio'/>/>
```

* `Double // (Hierachical Search)`
```
//div[contains(normalize-space(.), 'Target Text')]//button >> Finds div containing 'Target Text' and selects the button layer within it
//div[(normalize-space(.) = 'Target Text')]//div[1] >> Finds div with exact text match and selects the 2nd outermost div layer
```
* `.. (go back 1 layer)`
```
//div[normalize-space(.)= 'Child Layer']/.. >> Find child layer and go back 1
```
* `ancestor::@attribute[#], descendant::@attribute[#]`
```
//div[contains(normalize-space(.), 'Target Text')]/ancestor::*[3] >> Find div then go 3 layers up
//div[contains(normalize-space(.), 'Target Text')]/ancestor::div[3] >> Find div then go to the div layer 3 up (ignores other layer types)
```
