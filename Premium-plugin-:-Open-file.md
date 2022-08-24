# JSpreadsheet Plugin : openFile

You can buy this plugin on [Repo plugin openFile](https://repo.gbonnaire.fr/product/jss-plugin-openfile)
Demo is available on [demo](https://demo.gbonnaire.fr/jExcel/plugin.openfile.php)


# Features

- modal for open file CSV, XLS, XLSX from your computer (without throught by server)
- options on open (separator for csv, import style for XLSX, remove current sheets)

# Dependencies

- for v1.x [JSpreadsheet Pro v7](https://www.jspreadsheet.net/v7) 
- for v2.x [JSpreadsheet Pro v8](https://www.jspreadsheet.net/v8) 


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
			<td><code>allowShortcut</code></td>
			<td>Allow use shortcut CTRL + O for open file</td>
			<td><code>Boolean</code></td>
			<td><code>true</code></td>
		</tr>
		<tr>
			<td><code>icon_toolbar</code></td>
			<td>Material icon on toolbar</td>
			<td><code>String</code></td>
			<td><code>folder_open</code></td>
		</tr>
	</tbody>
</table>

## For translation
*If you use general translator, you can translate this plugin to replace "text_" by "openfile_"*
<table>
	<thead>
		<tr>
			<th>Option name</th>
			<th>Default Value</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><code>text_toolbar_badge</code></td>
			<td>Open file</td>
		</tr>
		<tr>
			<td><code>text_popup_title_options</code></td>
			<td>Options of import</td>
		</tr>
		<tr>
			<td><code>text_popup_removesheets</code></td>
			<td>Remove current sheets</td>
		</tr>
		<tr>
			<td><code>text_popup_csvdelimiter</code></td>
			<td>Delimiter fields in row</td>
		</tr>
		<tr>
			<td><code>text_popup_csvheaders</code></td>
			<td>First row is an header</td>
		</tr>
		<tr>
			<td><code>text_popup_loadstyle</code></td>
			<td>Load style from file</td>
		</tr>
		<tr>
			<td><code>text_loading_loadingsheet</code></td>
			<td>Loading sheet</td>
		</tr>
		<tr>
			<td><code>text_loading_creatingsheet</code></td>
			<td>Creating sheet</td>
		</tr>
		<tr>
			<td><code>text_loading_loadingdata</code></td>
			<td>Loading data in</td>
		</tr>
		<tr>
			<td><code>text_loading_calculatesheet</code></td>
			<td>Calculate data in</td>
		</tr>
	</tbody>
</table>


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
			<td><code>open() → Void</code></td>
			<td>open modal for choose file on local</td>
			<td><code>jspreadsheet.current.plugins.formula.hide();</code></td>
		</tr>
	</tbody>
</table>

# Events of plugin

<table>
	<thead>
		<tr>
			<th>Event</th>
			<th>Arguments</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><code>openfile_onload</code></td>
			<td><code>DOMElementJSS, instanceJSS</code></td>
			<td>After load file, this event is dispatched</td>
		</tr>
	</tbody>
</table>



# Get started
Header on page
```HTML
<script src="https://jsuites.net/v4/jsuites.js"></script>
<link rel="stylesheet" href="https://jsuites.net/v4/jsuites.css" type="text/css" />

<script src="https://jspreadsheet.com/v8/jspreadsheet.js"></script>
<link rel="stylesheet" href="https://jspreadsheet.com/v8/jspreadsheet.css" type="text/css" />

<script src="/path/to/jspreadsheet.openFile.js"></script>
```

Initialize plugin on JSpreadsheet
```JavaScript
jspreadsheet(document.getElementById('spreadsheet'), {
	...
	plugins: [
      ...
      { name:'openFile', plugin:jss_openfile },
      ...  
    ],
    ...
});
```


# Copyright and license

Copyright [GBonnaire.fr](https://www.gbonnaire.fr) and Code released under the commercail License. This plugin requiere license of [Repo.gbonnaire.fr](https://repo.gbonnaire.fr)