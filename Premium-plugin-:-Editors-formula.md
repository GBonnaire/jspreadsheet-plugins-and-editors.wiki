# Plugin Deprecated
Please use new plugin formula : [Plugin formula](https://github.com/GBonnaire/jspreadsheet-plugins-and-editors/wiki/Premium-plugin-:-Formula)
# JExcel Plugin : Editor formula


You can buy this plugin on [Repo plugin Editors Formula](https://repo.gbonnaire.fr/product/jexcel-plugin-editorsformula)
Demo is available on [demo formulabar + editors](https://demo.gbonnaire.fr/jExcel/plugin.formula.php)

# Features

- Select Range with colorization
- Multiline formula
- Improve NumberEditor and TextEditor

# Dependencies

- [JExcel Pro v5](https://www.jexcel.net/v5) or [JExcel Pro v7](https://www.jexcel.net/v7) 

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
			<td><code>replaceTextEditor</code></td>
			<td>Replace editor text of cell</td>
			<td><code>Boolean</code></td>
			<td><code>true</code></td>
		</tr>
		<tr>
			<td><code>replaceNumberEditor</code></td>
			<td>Replace editor number of cell</td>
			<td><code>Boolean</code></td>
			<td><code>true</code></td>
		</tr>
	</tbody>
</table>

# Get started
Header on page
```HTML
<script src="https://jexcel.net/v7/jexcel.js"></script>
<script src="https://jexcel.net/v7/jsuites.js"></script>
<link rel="stylesheet" href="https://jexcel.net/v7/jsuites.css" type="text/css" />
<link rel="stylesheet" href="https://jexcel.net/v7/jexcel.css" type="text/css" />

<script src="/path/to/jexcel.editors.formula.js"></script>
```

Initialize plugin on JExcel
```JavaScript
jexcel(document.getElementById('spreadsheet'), {
	...
	plugins: [
      ...
      { name:'editorsFormula', plugin:jexcel_editors_formula },
      ...  
    ],
    ...
});
```
## Example with custom formula
Header on page
```HTML
<script src="https://jexcel.net/v7/jexcel.js"></script>
<script src="https://jexcel.net/v7/jsuites.js"></script>
<link rel="stylesheet" href="https://jexcel.net/v7/jsuites.css" type="text/css" />
<link rel="stylesheet" href="https://jexcel.net/v7/jexcel.css" type="text/css" />

<script src="/path/to/jexcel.editors.formula.js"></script>
```

Initialize plugin on JExcel
```JavaScript
jexcel(document.getElementById('spreadsheet'), {
	...
	plugins: [
      ...
   	{ name:'editorsFormula', plugin:jexcel_editors_formula, options:{replaceTextEditor:false} },
      ...  
    ],
    ...
});
```

# Copyright and license

Copyright [GBonnaire.fr](https://www.gbonnaire.fr) and Code released under the MIT License and requiered license of [Repo.gbonnaire.fr](https://repo.gbonnaire.fr)