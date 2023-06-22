# JSpreadsheet Plugin : Formula editors advanced

## For JSpreadsheet v7:
You can buy this plugin on [Repo plugin formula](https://repo.gbonnaire.fr/product/jexcel-plugin-formula)
Demo is available on [demo formula](https://demo.gbonnaire.fr/jExcel/plugin.formula.php)

## For JSpreadsheet v8 or v9:
You can buy this plugin on [Repo plugin formula](https://repo.gbonnaire.fr/product/jss-plugin-formula)
Demo is available on [demo formula](https://demo.gbonnaire.fr/jss/plugin.formula.php)

# Features

- Add formulabar for write formula (highlighted)
- Tape F2 after selection cell, and your focus is on formula bar for edit.
- When cell is readonly, formulabar show on readonly value of cell.
- Input formula bar is in multiline, tape ALT+ENTER and new line is created on formula bar. 
- If cell type is not recognize for formula, first char "=" is denied.
- Range of cells present on formula is colored on focus in formula bar
- Support custom formula + documentation
- Support multi formula autocomplete + Documentation (helper)
- Change editor of cell with formula (highlighted) + Documentation
- Create an alias of formulas

# Dependencies

- for v1.x [JSpreadsheet Pro v7](https://www.jspreadsheet.com/v7) 
- for v2.x [JSpreadsheet Pro v8](https://www.jspreadsheet.com/v8) of [JSpreadsheet Pro v9](https://www.jspreadsheet.com/v9) and [Formula-Pro](https://jspreadsheet.com/products/formulas)

# Options of plugin
<table>
	<thead>
		<tr>
			<th>Option name</th>
			<th>Description</th>
			<th>Type</th>
			<th>Default Value</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><code>allowAutocomplete</code></td>
			<td>Allow autocomplete formula for help write formula</td>
			<td><code>Boolean</code></td>
			<td><code>true</code></td>
		</tr>
		<tr>
			<td><code>allowMultiline</code></td>
			<td>Allow multiline in editor</td>
			<td><code>Boolean</code></td>
			<td><code>true</code></td>
		</tr>
		<tr>
			<td><code>allowHighlightFormula</code></td>
			<td>Allow formula highlighted</td>
			<td><code>Boolean</code></td>
			<td><code>true</code></td>
		</tr>
		<tr>
			<td><code>allowHelper</code></td>
			<td>Allow show helper</td>
			<td><code>Boolean</code></td>
			<td><code>true</code></td>
		</tr>
		<tr>
			<td><code>autocompleteSearchApproximative</code></td>
			<td>Search if text is in formula (not only start by) </td>
			<td><code>Boolean</code></td>
			<td><code>false</code></td>
		</tr>
		<tr>
			<td><code>aliasFormulas</code></td>
			<td>Create automatically an alias of formula with documentation attached (@Since 2.3.0)<br>Example : <code> {"SI" : "SUMIF" }</code></td>
			<td><code>Object ( property key = new function, property value = function source)</code></td>
			<td><code>{}</code></td>
		</tr>
		<tr>
			<td><code>allowFormulaOnTypes</code></td>
			<td>Allow type of cell write formula start by "=". Each type is separate by space (@Since 2.1.0)</td>
			<td><code>String</code></td>
			<td><code>number text</code></td>
		</tr>
                <tr>
			<td><code>separatorOfArguments</code></td>
			<td>Separate of arguments in documentation</td>
			<td><code>String</code></td>
			<td><code>,</code></td>
		</tr>
	</tbody>
</table>

## For translation (required on v7)
<table>
	<thead>
		<tr>
			<th>Option name</th>
			<th>Default Value</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><code>text_about</code></td>
			<td>About</td>
		</tr>
		<tr>
			<td><code>text_example</code></td>
			<td>Example</td>
		</tr>
		<tr>
			<td><code>text_orientation</code></td>
			<td>Orientation</td>
		</tr>
		<tr>
			<td><code>text_results</code></td>
			<td>Results</td>
		</tr>
		<tr>
			<td><code>text_parameters</code></td>
			<td>Parameters</td>
		</tr>
		<tr>
			<td><code>text_link</code></td>
			<td>Learn more</td>
		</tr>
	</tbody>
</table>

For JSS v8 you can use dictionary with jSuites
```JavaScript
jSuites.setDictionary({
    "Example": "Exemple",
    "Results": "Resultats",
    "Parameters": "Paramètres",
    "Learn more": "En savoir plus",
    "Read more": "Lire plus",
});
```
# Methods of plugin

<table>
	<thead>
		<tr>
			<th>Method</th>
			<th>Description</th>
			<th>Example</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><code>hideBar() → Void</code></td>
			<td>Hide formula bar</td>
			<td><code>jspreadsheet.current.plugins.formula.hide();</code></td>
		</tr>
                <tr>
			<td><code>refreshDoc() → Void</code></td>
			<td>Refresh Documentation after edit element of Formula documentation</td>
			<td><code>jspreadsheet.current.plugins.formula.refreshDoc();</code></td>
		</tr>
                <tr>
			<td><code>showBar() → Void</code></td>
			<td>Show formula bar</td>
			<td><code>jspreadsheet.current.plugins.formula.show();</code></td>
		</tr>
                <tr>
                        <td><code>formulabarInput</code></td>
			<td>Get Element of formula</td>
			<td><code>jspreadsheet.current.plugins.formula.formulabarInput</code></td>
                </tr>
	</tbody>
</table>

# Formula documentation

You can write your documentation of formulas, by default, this documentation is the same of Google Sheet formula. For write your documentation, add new item on the var <code>jspreadsheet.formulasDoc</code>

1 item of jspreadsheet.formulasDoc is construct like : 
```JavaScript
jspreadsheet.formulasDoc['MYFUNCTION()'] = {
       syntax:"MYFUNCTION(value, value)",
       about:"My custom function description ",
       examples:"MYFUNCTION(2008, 7) equals 25",
       params:[
           {type:"Float", comment:"First value"},
           {type:"Float", comment:"Second value"}
        ],
       link:"https://mydocs.domain.ext/doc/123456"
};
```
Important on <code>jspreadsheet.formulasDoc</code> object, define key property formula with () to end else it considers it as a variable.

<table>
	<thead>
		<tr>
			<th>Property name</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><code>syntax</code></td>
			<td>Syntax of your formula</td>
		</tr>
                <tr>
			<td><code>description</code></td>
			<td>Description of your formula</td>
		</tr>
                <tr>
			<td><code>examples</code></td>
			<td>Example of your formula</td>
		</tr>
                <tr>
			<td><code>params (Array)</code></td>
			<td>Array for description parameters with for 1 param : <code>type</code> and <code>comment</code></td>
		</tr>
                <tr>
			<td><code>link</code></td>
			<td>
                             Link for external documentation.
<code>link</code> can to be : 

* string : Url of page
* object : 
```JavaScript
{
  url: "UrlOfPage",
  text: "Label of Button",
  callback: function(documentation) {/* your action on click */}
}
```
* function on load whom return void, juste change buttonElement properties: 
```JavaScript
function(buttonElement, documentation) {
   // Exemple
   buttonElement.href = "yourUrl";
   buttonElement.addEventListener("click", (e) => {});
   // ....
}
```
</td>
		</tr>
	</tbody>
</table>

# Get started
Header on page for v7
```HTML
<script src="https://jspreadsheet.com/v7/jspreadsheet.js"></script>
<script src="https://jspreadsheet.com/v7/jsuites.js"></script>
<link rel="stylesheet" href="https://jspreadsheet.com/v7/jsuites.css" type="text/css" />
<link rel="stylesheet" href="https://jspreadsheet.com/v7/jspreadsheet.css" type="text/css" />

<script src="/path/to/jss.formula.js"></script>
<link rel="stylesheet" href="/path/to/jss.formula.css" type="text/css" />
```

Header on page for v8
```HTML
<script src="https://jsuites.net/v4/jsuites.js"></script>
<link rel="stylesheet" href="https://jsuites.net/v4/jsuites.css" type="text/css" />

<script src="https://jspreadsheet.com/v8/jspreadsheet.js"></script>
<link rel="stylesheet" href="https://jspreadsheet.com/v8/jspreadsheet.css" type="text/css" />

<script src="http://www.jspreadsheet.com/v8/plugins/formula.js"></script>

<script src="/path/to/jss.formula.js"></script>
<link rel="stylesheet" href="/path/to/jss.formula.css" type="text/css" />
```

Initialize plugin on JSpreadsheet
```JavaScript
jspreadsheet(document.getElementById('spreadsheet'), {
	...
	plugins: [
      ...
      { 
         name:'formula',
         plugin:jss_formula,
         options:{
            allowFormulaOnTypes: "myCustomEditor",
            allowAutocomplete: false,
            allowHelper: false,
         }
      },
      ...  
    ],
    ...
});
```
## Example with custom formula
Add on header of page after loading plugin
```HTML
<script>
   var MY_CUSTOM_FORMULA = function(a,b) {return a+b;};
   jspreadsheet.formulasDoc["MY_CUSTOM_FORMULA()"] = {syntax:"MY_CUSTOM_FORMULA(number,number)",about:"One custom formula for test"};
</script>
```

Initialize plugin on JSpreadsheet
```JavaScript
jspreadsheet(document.getElementById('spreadsheet'), {
	...
	plugins: [
      ...
   	{ name:'formula', plugin:jss_formula },
      ...  
    ],
    ...
});
```

# Copyright and license

Copyright [GBonnaire.fr](https://www.gbonnaire.fr) and Code released under the commercial License. This plugin required license of [Repo.gbonnaire.fr](https://repo.gbonnaire.fr)