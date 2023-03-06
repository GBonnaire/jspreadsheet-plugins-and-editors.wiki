# JSpreadsheet Plugin : Formulas statistics

## For JSpreadsheet v8 or v9:
You can buy this plugin on [Repo plugin formulas statistics](https://repo.gbonnaire.fr/product/jss-formulas-statistics)
Demo is available on [demo formula](https://demo.gbonnaire.fr/jss/plugin.statistics.php)

# Features

add formulas based on jStat(javascript) :
* ARITHMETICMEAN
* CUBICMEAN
* GASTWIRTHCOHENMEAN
* GEOMETRICMEAN
* HARMONICMEAN
* MEDIAN
* MIDRANGE
* MODE
* ROOTMEANSQUARE
* WINSORISEDMEAN
* BARNARDSTEST (WALD, NUISANCE, PONTAILED, PTWOTAILED)
* BINOMIALTEST (PEXACTLY, PFEWER, PATMOST, PMORE, PATLEAST)
* CHISQUAREDTEST (PEARSONCHISQUARED, DEGREESOFFREEDOM, SIGNIFICANCE)
* FISHERSEXACTTEST
* MANNWHITNEYU (ZSCORE, PONETAILED, PTWOTAILED)
* SIGNTEST (PMORE, PATLEAST)
* STUDENTSTTESTONESAMPLE (TSTATISTIC, DEGREESOFFREEDOM, PONESIDED, PTWOSIDED)
* STUDENTSTTESTTWOSAMPLES (TSTATISTIC, DEGREESOFFREEDOM, MISSINGS, PONESIDED, PTWOSIDED)
* ANOVA (FSCORE, FTEST)

# Dependencies
- [JSpreadsheet Pro v8](https://www.jspreadsheet.com/v8) of [JSpreadsheet Pro v9](https://www.jspreadsheet.com/v9) and [Formula-Pro](https://jspreadsheet.com/products/formulas)
- Compatible with plugin [tooltip](https://github.com/GBonnaire/jspreadsheet-plugins-and-editors/wiki/Premium-plugin-:-Tooltip)

# Options of plugin
none

# translation
none

# Formula documentation

You can overwrite documentation of formulas, by default, this documentation is the same of documentation JStat. For write your documentation, set documentation on the var <code>jspreadsheet.formulasDoc</code>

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
			<td>Link for external documentation</td>
		</tr>
	</tbody>
</table>

# Get started
```HTML
<script src="https://jsuites.net/v4/jsuites.js"></script>
<link rel="stylesheet" href="https://jsuites.net/v4/jsuites.css" type="text/css" />

<script src="https://jspreadsheet.com/v8/jspreadsheet.js"></script>
<link rel="stylesheet" href="https://jspreadsheet.com/v8/jspreadsheet.css" type="text/css" />

<script src="http://www.jspreadsheet.com/v8/plugins/formula.js"></script>
<!-- Optional -->
<script src="plugins/premiums/jss.tooltip.js"></script>
<link rel="stylesheet" href="plugins/premiums/jss.tooltip.css" type="text/css" />

<!-- init plugins statistics -->
<script>
    // Initialisation
    //Precision
    formula.adjustPrecision = true;
    // Extensions
    jspreadsheet.setExtensions({ formula, statistics });
</script>
```

Initialize plugin on JSpreadsheet
```JavaScript
jspreadsheet(document.getElementById('spreadsheet'), {
	...
	plugins: [
      ...
      { name:'tooltip', plugin:jss_tooltip }, // Optional
      ...  
    ],
    ...
});
```

# Copyright and license

Copyright [GBonnaire.fr](https://www.gbonnaire.fr) and Code released under the commercial License. This plugin required license of [Repo.gbonnaire.fr](https://repo.gbonnaire.fr)