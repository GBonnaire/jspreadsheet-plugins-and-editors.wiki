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

# Documentations formulas

### Formulas
<table>
  <tr>
    <td>Syntax</td>
    <td>Parameters</td>
    <td>About</td>
    <td>Example</td>
    <td>Result of Example</td>
  </tr>
  <tr>
    <td>ARITHMETICMEAN(Range)</td>
    <td>
      <code>Range: Range of cells (A1:A3)</code></td>
<td>
      Measures of central tendency: Computes the arithmetic mean of the values
      in a dataset.
    </td>
    <td>=ARITHMETICMEAN(1, 3, 7, 4, 12, 4, 4, 7, 3, 6, 7, 1, 2)</td>
    <td>4.69230…</td>
  </tr>
  <tr>
    <td>CUBICMEAN(Range)</td>
    <td>
     <code>Range: Range of cells (A1:A3)</code></td>
<td>
      Measures of central tendency: Computes the cubic mean of the values in a
      dataset.
    </td>
    <td>=CUBICMEAN(1, 3, 7, 4, 12, 4, 4, 7, 3, 6, 7, 1, 2)</td>
    <td>6.28600…</td>
  </tr>
  <tr>
    <td>GASTWIRTHCOHENMEAN(Range, [alpha=0.25], [lambda=0.25])</td>
    <td>
     <code>Range: Range of cells (A1:A3)
Alpha: Optional, Default: 0.25, must be within the range of [0, 0.5]
Lambda: Optional, Default: 0.25, must be within the range of [0, 0.5]</code></td>
<td>
      Measures of central tendency: Computes the
      Gastwirth-Cohen mean of the values in a dataset. alpha and lambda must be
      within the range of [0, 0.5]. If the scale of measure of the column given
      by data is not ordinal or of higher order or if alpha or lambda are
      outside of the range of [0, 0.5], it will return an error.
    </td>
    <td>=GASTWIRTHCOHENMEAN([1, 3, 7, 4, 12, 4, 6, 7, 1, 2], 0.3, 0.1)</td>
    <td>4.1000…</td>
  </tr>
  <tr>
    <td>GEOMETRICMEAN(Range)</td>
    <td>
     <code>Range: Range of cells (A1:A3)</code></td>
<td>
      Measures of central tendency: Computes the geometric mean of the values in
      a dataset. If any non-positive values are supplied, this method will
      return undefined.
    </td>
    <td>=GEOMETRICMEAN(1, 3, 7, 4, 12, 4, 4, 7, 3, 6, 7, 1, 2)</td>
    <td>3.74447…</td>
  </tr>
  <tr>
    <td>HARMONICMEAN(Range)</td>
    <td>
     <code>Range: Range of cells (A1:A3)</code></td>
<td>
      Measures of central tendency: Computes the harmonic mean of the values in
      a dataset.
    </td>
    <td>=HARMONICMEAN(1, 3, 7, 4, 12, 4, 4, 7, 3, 6, 7, 1, 2)</td>
    <td>2.82901…</td>
  </tr>
  <tr>
   <code>Range: Range of cells (A1:A3)</code></td>
<td>
    <td>MEDIAN(Range)</td>
<td><code>Range: Range of cells (A1:A3)</code></td>
    <td>Measures of central tendency: Retrieves the median of a dataset.</td>
    <td>=MEDIAN(1, 3, 7, 4, 12, 4, 4, 7, 3, 6, 7, 1, 2)</td>
    <td>4</td>
  </tr>
  <tr>
    <td>MIDRANGE(Range)</td>
    <td>
     <code>Range: Range of cells (A1:A3)</code></td>
<td>
      Measures of central tendency: Computes the mid-range of a dataset. If the
      scale of measure of the column given by data is not ordinal or of higher
      order, it will return an error
    </td>
    <td>=MIDRANGE(1, 3, 7, 4, 12, 4, 4, 7, 3, 6, 7, 1, 2)</td>
    <td>6.5</td>
  </tr>
  <tr>
    <td>MODE(Range)</td>
    <td>
     <code>Range: Range of cells (A1:A3)</code></td>
<td>
      Measures of central tendency: Retrieves the most frequent value in a
      dataset. If there are two or more most common values of equal frequency,
      an array with these values will be returned.
    </td>
    <td>=MODE(1, 3, 7, 4, 12, 4, 4, 7, 3, 6, 7, 1, 2)</td>
    <td>[4, 7]</td>
  </tr>
  <tr>
    <td>ROOTMEANSQUARE(Range)</td>
    <td>
     <code>Range: Range of cells (A1:A3)</code></td>
<td>
      Measures of central tendency: Computes the root mean square of the values
      in a dataset. If the scale of measure of the column given by data is not
      interval or of higher order, it will return an error.
    </td>
    <td>=ROOTMEANSQUARE(1, 3, 7, 4, 12, 4, 4, 7, 3, 6, 7, 1, 2)</td>
    <td>5.54006…</td>
  </tr>
  <tr>
    <td>WINSORISEDMEAN(Range, percentage)</td>
    <td>
     <code>Range: Range of cells (A1:A3)
Percentage: must be in range [0, 0.5]</code></td>
<td>
      Measures of central tendency: Computes the Winsorised (truncated) mean of
      the values in a dataset. Note, that for every truncated value of the
      sorted list, the now most extreme value will be repeated in its place,
      e.g. in a 10% truncated list of twenty values both the originally third
      and the 18th value in order will be repeated twice in order to replace the
      truncated first, second and 19th and 20th values, respectively. It’s
      commonly used to discard outliers that are within the outermost percentage
      per cent of values on either end of the full range. percentage must be an
      integer or floating point number within the range of [0, 0.5]. If the
      scale of measure of the column given by data is not interval or of higher
      order, it will return an error
    </td>
    <td>=WINSORISEDMEAN([1, 3, 7, 4, 12, 4, 4, 7, 3, 6, 7, 1, 2], 0.33)</td>
    <td>4.38461…</td>
  </tr>
  <tr>
    <td>
      BARNARDSTEST.WALD(firstColumn: Range, secondColumn: Range,
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return wald value of barnardsTest<br>
	  Statistical tests - nonparametric: Computes
      Barnard’s exact test for two nominal, dichotomous (i.e. no more than two
      manifestations) variables firstColumn and secondColumn. Its result gives
      the exact probability that the particular observations in the given data
      can be made if the null hypothesis that both variables are independent
      from another holds true. however it is computationally more resource
      demanding.<br>
	  This method returns an object storing the Wald
      statistic wald, the one- and two-tailed significance and the nuisance
      parameter nuisance for which this significance is largest.
    </td>
    <td>
      =BARNARDSTEST.WALD(["female","female","female","female","female","female","female","female","male","male","male","male","male","male","male","male","male"],["yes","yes","no","no","no","no","no","no","yes","yes","yes","yes","yes","yes","yes","no","no"])
    </td>
    <td>-2.17608…</td>
  </tr>
  <tr>
    <td>
      BARNARDSTEST.NUISANCE(firstColumn: Range, secondColumn: Range,
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return nuisance value of barnardsTest<br>
	  Statistical tests - nonparametric: Computes
      Barnard’s exact test for two nominal, dichotomous (i.e. no more than two
      manifestations) variables firstColumn and secondColumn. Its result gives
      the exact probability that the particular observations in the given data
      can be made if the null hypothesis that both variables are independent
      from another holds true. however it is computationally more resource
      demanding.<br>
	  This method returns an object storing the Wald
      statistic wald, the one- and two-tailed significance and the nuisance
      parameter nuisance for which this significance is largest.
    </td>
    <td>
      =BARNARDSTEST.NUISANCE(["female","female","female","female","female","female","female","female","male","male","male","male","male","male","male","male","male"],["yes","yes","no","no","no","no","no","no","yes","yes","yes","yes","yes","yes","yes","no","no"])
    </td>
    <td>0.50001…</td>
  </tr>
  <tr>
    <td>
      BARNARDSTEST.PONETAILED(firstColumn: Range, secondColumn: Range,
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pOneTailed value of barnardsTest<br>
	  Statistical tests - nonparametric: Computes
      Barnard’s exact test for two nominal, dichotomous (i.e. no more than two
      manifestations) variables firstColumn and secondColumn. Its result gives
      the exact probability that the particular observations in the given data
      can be made if the null hypothesis that both variables are independent
      from another holds true. however it is computationally more resource
      demanding.<br>
	  This method returns an object storing the Wald
      statistic wald, the one- and two-tailed significance and the nuisance
      parameter nuisance for which this significance is largest.
    </td>
    <td>
      =BARNARDSTEST.PONETAILED(["female","female","female","female","female","female","female","female","male","male","male","male","male","male","male","male","male"],["yes","yes","no","no","no","no","no","no","yes","yes","yes","yes","yes","yes","yes","no","no"])
    </td>
    <td>0.02452…</td>
  </tr>
  <tr>
    <td>
      BARNARDSTEST.PTWOTAILED(firstColumn: Range, secondColumn: Range,
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pTwoTailed value of barnardsTest<br>
	  Statistical tests - nonparametric: Computes
      Barnard’s exact test for two nominal, dichotomous (i.e. no more than two
      manifestations) variables firstColumn and secondColumn. Its result gives
      the exact probability that the particular observations in the given data
      can be made if the null hypothesis that both variables are independent
      from another holds true. however it is computationally more resource
      demanding.<br>
	  This method returns an object storing the Wald
      statistic wald, the one- and two-tailed significance and the nuisance
      parameter nuisance for which this significance is largest.
    </td>
    <td>
      =BARNARDSTEST.PTWOTAILED(["female","female","female","female","female","female","female","female","male","male","male","male","male","male","male","male","male"],["yes","yes","no","no","no","no","no","no","yes","yes","yes","yes","yes","yes","yes","no","no"])
    </td>
    <td>0.04904…</td>
  </tr>
  <tr>
    <td>
      BINOMIALTEST.PEXACTLY(Range, valueToTest, [alpha=0.5], [epsilon=0.00001],
      [spougeConstant=40])
    </td>
    <td>
     <code>Range: Range of cells (A1:A3)
valueToTest: String
Alpha: Optional, Default: 0.5
epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pExactly value of binomialTest<br>
	  Statistical tests - nonparametric: Computes the
      binomial test for the values of a nominal, dichotomous (i.e. no more than
      two manifestations) variable data that can be either the name of a column
      (string) or an array of values. Its result is the probability that the
      observation of the values of data could be made if the event valueToTest
      is assumed to happen with a chance of alpha. This method returns the test
      result for exactly, fewer (or exactly), and more (or exactly) as many
      events valueToTest can be observed.
    </td>
    <td>
      =BINOMIALTEST.PEXACTLY(["no","no","no","no","no","no","no","yes","yes","yes","yes","yes"],
      "yes", 0.8)
    </td>
    <td>0.00332…</td>
  </tr>
  <tr>
    <td>
      BINOMIALTEST.PFEWER(Range, valueToTest, [alpha=0.5], [epsilon=0.00001],
      [spougeConstant=40])
    </td>
    <td>
     <code>Range: Range of cells (A1:A3)
valueToTest: String
Alpha: Optional, Default: 0.5
epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pFewer value of binomialTest<br>
	  Statistical tests - nonparametric: Computes the
      binomial test for the values of a nominal, dichotomous (i.e. no more than
      two manifestations) variable data that can be either the name of a column
      (string) or an array of values. Its result is the probability that the
      observation of the values of data could be made if the event valueToTest
      is assumed to happen with a chance of alpha. This method returns the test
      result for exactly, fewer (or exactly), and more (or exactly) as many
      events valueToTest can be observed.
    </td>
    <td>
      =BINOMIALTEST.PFEWER(["no","no","no","no","no","no","no","yes","yes","yes","yes","yes"],
      "yes", 0.8)
    </td>
    <td>0.00058…</td>
  </tr>
  <tr>
    <td>
      BINOMIALTEST.PATMOST(Range, valueToTest, [alpha=0.5], [epsilon=0.00001],
      [spougeConstant=40])
    </td>
    <td>
     <code>Range: Range of cells (A1:A3)
valueToTest: String
Alpha: Optional, Default: 0.5
epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pAtMost value of binomialTest<br>
	  Statistical tests - nonparametric: Computes the
      binomial test for the values of a nominal, dichotomous (i.e. no more than
      two manifestations) variable data that can be either the name of a column
      (string) or an array of values. Its result is the probability that the
      observation of the values of data could be made if the event valueToTest
      is assumed to happen with a chance of alpha. This method returns the test
      result for exactly, fewer (or exactly), and more (or exactly) as many
      events valueToTest can be observed.
    </td>
    <td>
      =BINOMIALTEST.PATMOST(["no","no","no","no","no","no","no","yes","yes","yes","yes","yes"],
      "yes", 0.8)
    </td>
    <td>0.00390…</td>
  </tr>
  <tr>
    <td>
      BINOMIALTEST.PMORE(Range, valueToTest, [alpha=0.5], [epsilon=0.00001],
      [spougeConstant=40])
    </td>
    <td>
     <code>Range: Range of cells (A1:A3)
valueToTest: String
Alpha: Optional, Default: 0.5
epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pMore value of binomialTest<br>
	  Statistical tests - nonparametric: Computes the
      binomial test for the values of a nominal, dichotomous (i.e. no more than
      two manifestations) variable data that can be either the name of a column
      (string) or an array of values. Its result is the probability that the
      observation of the values of data could be made if the event valueToTest
      is assumed to happen with a chance of alpha. This method returns the test
      result for exactly, fewer (or exactly), and more (or exactly) as many
      events valueToTest can be observed.
    </td>
    <td>
      =BINOMIALTEST.PMORE(["no","no","no","no","no","no","no","yes","yes","yes","yes","yes"],
      "yes", 0.8)
    </td>
    <td>0.99609…</td>
  </tr>
  <tr>
    <td>
      BINOMIALTEST.PATLEAST(Range, valueToTest, [alpha=0.5], [epsilon=0.00001],
      [spougeConstant=40])
    </td>
    <td>
     <code>Range: Range of cells (A1:A3)
      	valueToTest: String
      	Alpha: Optional, Default: 0.5
      	epsilon: Optional, Default: 0.00001, Cf Settings
      	spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pAtLeast value of binomialTest<br>
	  Statistical tests - nonparametric: Computes the
      binomial test for the values of a nominal, dichotomous (i.e. no more than
      two manifestations) variable data that can be either the name of a column
      (string) or an array of values. Its result is the probability that the
      observation of the values of data could be made if the event valueToTest
      is assumed to happen with a chance of alpha. This method returns the test
      result for exactly, fewer (or exactly), and more (or exactly) as many
      events valueToTest can be observed.
    </td>
    <td>
      =BINOMIALTEST.PATLEAST(["no","no","no","no","no","no","no","yes","yes","yes","yes","yes"],
      "yes", 0.8)
    </td>
    <td>0.99941…</td>
  </tr>
  <tr>
    <td>
      CHISQUAREDTEST.PEARSONCHISQUARED(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='nominal'], [scaleOfSecondColumn='nominal'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Optional, Default: nominal, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: nominal, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return PearsonChiSquared value of chiSquaredTest<br>
	  Statistical tests - nonparametric: Computes the
      Chi-squared test for two ordinal or nominal variables firstColumn and
      secondColumn. Its result gives the exact probability that the particular
      observations in the given data can be made if the null hypothesis that
      both variables are independent from another holds true.
    </td>
    <td>=CHISQUAREDTEST.PEARSONCHISQUARED(A1:A6,B1:B6)</td>
    <td>0.04146…</td>
  </tr>
  <tr>
    <td>
      CHISQUAREDTEST.DEGREESOFFREEDOM(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='nominal'], [scaleOfSecondColumn='nominal'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Optional, Default: nominal, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: nominal, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return degreesOfFreedom value of chiSquaredTest<br>
	  Statistical tests - nonparametric: Computes the
      Chi-squared test for two ordinal or nominal variables firstColumn and
      secondColumn. Its result gives the exact probability that the particular
      observations in the given data can be made if the null hypothesis that
      both variables are independent from another holds true.
    </td>
    <td>=CHISQUAREDTEST.DEGREESOFFREEDOM(A1:A6,B1:B6)</td>
    <td>-1.91880…</td>
  </tr>
  <tr>
    <td>
      CHISQUAREDTEST.SIGNIFICANCE(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='nominal'], [scaleOfSecondColumn='nominal'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Optional, Default: nominal, cale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: nominal, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return significance value of chiSquaredTest<br>
	  Statistical tests - nonparametric: Computes the
      Chi-squared test for two ordinal or nominal variables firstColumn and
      secondColumn. Its result gives the exact probability that the particular
      observations in the given data can be made if the null hypothesis that
      both variables are independent from another holds true.
    </td>
    <td>=CHISQUAREDTEST.SIGNIFICANCE(A1:A6,B1:B6)</td>
    <td>0.02749…</td>
  </tr>
  <tr>
    <td>
      FISHERSEXACTTEST(firstColumn: Range, secondColumn: Range,
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Statistical tests - nonparametric: Computes
      Barnard’s exact test for two nominal, dichotomous (i.e. no more than two
      manifestations) variables firstColumn and secondColumn. Its result gives
      the exact probability that the particular observations in the given data
      can be made if the null hypothesis that both variables are independent
      from another holds true. however it is computationally more resource
      demanding.<br>
	  This method returns an object storing the Wald
      statistic wald, the one- and two-tailed significance and the nuisance
      parameter nuisance for which this significance is largest.
    </td>
    <td>
      =FISHERSEXACTTEST(["female","female","female","female","female","female","female","female","male","male","male","male","male","male","male","male","male"],["yes","yes","no","no","no","no","no","no","yes","yes","yes","yes","yes","yes","yes","no","no"])
    </td>
    <td>0.05499…</td>
  </tr>
  <tr>
    <td>
      MANNWHITNEYU.ZSCORE(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='nominal'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Optional, Default: nominal, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return zScore value of mannWhitneyU<br>
	  Statistical tests - nonparametric: Performs the
      Mann-Whitney U test on the values of firstColumn assigned to the two
      groups given by the variable secondColumn. It tests the null hypothesis
      that it is equally likely that a randomly selected sample from one group
      is less or greater than another from the other group. This test compares
      the rank sums of the observed data and computes a statistic that is
      normally distributed, however does not require the assumption of a
      normally distributed variable. This method returns the Mann-Whitney U
      along with its associated z-score and both p-values for one- and two-sided
      null hypotheses.
    </td>
    <td>
      =MANNWHITNEYU.ZSCORE(["MALE", "FEMALE", "MALE", "FEMALE", "FEMALE",
      "MALE", "FEMALE", "FEMALE", "FEMALE", "MALE"],[2150, 1800, 2300, 1600,
      1700, 2000, 1850, 2200, 1750, 2050],ZSCORE)
    </td>
    <td>2</td>
  </tr>
  <tr>
    <td>
      MANNWHITNEYU.PONETAILED(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='nominal'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Optional, Default: nominal, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pOneTailed value of mannWhitneyU<br>
	  Statistical tests - nonparametric: Performs the
      Mann-Whitney U test on the values of firstColumn assigned to the two
      groups given by the variable secondColumn. It tests the null hypothesis
      that it is equally likely that a randomly selected sample from one group
      is less or greater than another from the other group. This test compares
      the rank sums of the observed data and computes a statistic that is
      normally distributed, however does not require the assumption of a
      normally distributed variable. This method returns the Mann-Whitney U
      along with its associated z-score and both p-values for one- and two-sided
      null hypotheses.
    </td>
    <td>
      =MANNWHITNEYU.PONETAILED(["MALE", "FEMALE", "MALE", "FEMALE", "FEMALE",
      "MALE", "FEMALE", "FEMALE", "FEMALE", "MALE"],[2150, 1800, 2300, 1600,
      1700, 2000, 1850, 2200, 1750, 2050],ZSCORE)
    </td>
    <td>0.04394…</td>
  </tr>
  <tr>
    <td>
      MANNWHITNEYU.PTWOTAILED(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='nominal'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Optional, Default: nominal, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pTwoTailed value of mannWhitneyU<br>
	  Statistical tests - nonparametric: Performs the
      Mann-Whitney U test on the values of firstColumn assigned to the two
      groups given by the variable secondColumn. It tests the null hypothesis
      that it is equally likely that a randomly selected sample from one group
      is less or greater than another from the other group. This test compares
      the rank sums of the observed data and computes a statistic that is
      normally distributed, however does not require the assumption of a
      normally distributed variable. This method returns the Mann-Whitney U
      along with its associated z-score and both p-values for one- and two-sided
      null hypotheses.
    </td>
    <td>
      =MANNWHITNEYU.PTWOTAILED(["MALE", "FEMALE", "MALE", "FEMALE", "FEMALE",
      "MALE", "FEMALE", "FEMALE", "FEMALE", "MALE"],[2150, 1800, 2300, 1600,
      1700, 2000, 1850, 2200, 1750, 2050],ZSCORE)
    </td>
    <td>0.01074…</td>
  </tr>
  <tr>
    <td>
      SIGNTEST.POSITIVES(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='metric'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return positives value of signTest<br>
	  Statistical tests - nonparametric: Computes the sign
      test for two variables firstColumn and secondColumn by comparing the
      values in pairs of observations and counting the amount of pairs where the
      value for firstColumn is larger than that for secondColumn, returned as
      positives. The order of these variables is therefore important, i.e. all
      calculated significance parameters should be interpreted in regard to the
      number of positives under the assumption that the null hypothesis of
      equally likelihood that any pair can yield a negative or a positive
      difference.
    </td>
    <td>
      =SIGNTEST.POSITIVES([80, 78, 92, 76, 94, 93, 82, 104, 74, 84],[83, 82, 94,
      64, 96, 97, 83, 87, 77, 85])
    </td>
    <td>0.05468…</td>
  </tr>
  <tr>
    <td>
      SIGNTEST.PEXACTLY(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='metric'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pExactly value of signTest<br>
	  Statistical tests - nonparametric: Computes the sign
      test for two variables firstColumn and secondColumn by comparing the
      values in pairs of observations and counting the amount of pairs where the
      value for firstColumn is larger than that for secondColumn, returned as
      positives. The order of these variables is therefore important, i.e. all
      calculated significance parameters should be interpreted in regard to the
      number of positives under the assumption that the null hypothesis of
      equally likelihood that any pair can yield a negative or a positive
      difference.
    </td>
    <td>
      =SIGNTEST.PEXACTLY([80, 78, 92, 76, 94, 93, 82, 104, 74, 84],[83, 82, 94,
      64, 96, 97, 83, 87, 77, 85])
    </td>
    <td>0.94531…</td>
  </tr>
  <tr>
    <td>
      SIGNTEST.PFEWER(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='metric'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pFewer value of signTest<br>
	  Statistical tests - nonparametric: Computes the sign
      test for two variables firstColumn and secondColumn by comparing the
      values in pairs of observations and counting the amount of pairs where the
      value for firstColumn is larger than that for secondColumn, returned as
      positives. The order of these variables is therefore important, i.e. all
      calculated significance parameters should be interpreted in regard to the
      number of positives under the assumption that the null hypothesis of
      equally likelihood that any pair can yield a negative or a positive
      difference.
    </td>
    <td>
      =SIGNTEST.PFEWER([80, 78, 92, 76, 94, 93, 82, 104, 74, 84],[83, 82, 94,
      64, 96, 97, 83, 87, 77, 85])
    </td>
    <td>0.94531…</td>
  </tr>
  <tr>
    <td>
      SIGNTEST.PATMOST(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='metric'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pAtMost value of signTest<br>
	  Statistical tests - nonparametric: Computes the sign
      test for two variables firstColumn and secondColumn by comparing the
      values in pairs of observations and counting the amount of pairs where the
      value for firstColumn is larger than that for secondColumn, returned as
      positives. The order of these variables is therefore important, i.e. all
      calculated significance parameters should be interpreted in regard to the
      number of positives under the assumption that the null hypothesis of
      equally likelihood that any pair can yield a negative or a positive
      difference.
    </td>
    <td>
      =SIGNTEST.PATMOST([80, 78, 92, 76, 94, 93, 82, 104, 74, 84],[83, 82, 94,
      64, 96, 97, 83, 87, 77, 85])
    </td>
    <td>-3.51631…</td>
  </tr>
  <tr>
    <td>
      SIGNTEST.PMORE(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='metric'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pMore value of signTest<br>
	  Statistical tests - nonparametric: Computes the sign test for two variables
      firstColumn and secondColumn by comparing the values in pairs of
      observations and counting the amount of pairs where the value for
      firstColumn is larger than that for secondColumn, returned as positives.
      The order of these variables is therefore important, i.e. all calculated
      significance parameters should be interpreted in regard to the number of
      positives under the assumption that the null hypothesis of equally
      likelihood that any pair can yield a negative or a positive difference.
    </td>
    <td>
      =SIGNTEST.PMORE([80, 78, 92, 76, 94, 93, 82, 104, 74, 84],[83, 82, 94, 64,
      96, 97, 83, 87, 77, 85])
    </td>
    <td>9</td>
  </tr>
  <tr>
    <td>
      SIGNTEST.PATLEAST(firstColumn: Range, secondColumn: Range,
      [scaleOfFirstColumn='metric'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
scaleOfFirstColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pAtLeast value of signTest<br>
	  Statistical tests - nonparametric: Computes the sign
      test for two variables firstColumn and secondColumn by comparing the
      values in pairs of observations and counting the amount of pairs where the
      value for firstColumn is larger than that for secondColumn, returned as
      positives. The order of these variables is therefore important, i.e. all
      calculated significance parameters should be interpreted in regard to the
      number of positives under the assumption that the null hypothesis of
      equally likelihood that any pair can yield a negative or a positive
      difference.
    </td>
    <td>
      =SIGNTEST.PATLEAST([80, 78, 92, 76, 94, 93, 82, 104, 74, 84],[83, 82, 94,
      64, 96, 97, 83, 87, 77, 85])
    </td>
    <td>0.00327…</td>
  </tr>
  <tr>
    <td>
      STUDENTSTTESTONESAMPLE.TSTATISTIC(Range, nullHypothesisMean,
      [scale='metric'], [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>Range: Range of cells (A1:A3)
nullHypothesisMean: number
scale: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return tStatistic value of studentsTTestOneSample<br>
	  Statistical tests - parametric: Computes
      Student’s one sample t-test for the values of a variable given by column.
      It examines if the arithmetic mean of a sample column is equal to the
      predefined or suspected arithmetic mean nullHypothesisMean. This method
      returns the associated t-statistic, the degrees of freedom and both one-
      and two-sided probabilities that the given observation can be made if the
      null hypothesis of equal arithmetic means is to hold true.
    </td>
    <td>
      =STUDENTSTTESTONESAMPLE.TSTATISTIC([185, 201, 193, 184, 180, 176, 193,
      182, 197, 204], 200)
    </td>
    <td>0.00655…</td>
  </tr>
  <tr>
    <td>
      STUDENTSTTESTONESAMPLE.DEGREESOFFREEDOM(Range, nullHypothesisMean,
      [scale='metric'], [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>Range: Range of cells (A1:A3)
nullHypothesisMean: number
scale: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return degreesOfFreedom value of studentsTTestOneSample<br>
	  Statistical tests - parametric: Computes
      Student’s one sample t-test for the values of a variable given by column.
      It examines if the arithmetic mean of a sample column is equal to the
      predefined or suspected arithmetic mean nullHypothesisMean. This method
      returns the associated t-statistic, the degrees of freedom and both one-
      and two-sided probabilities that the given observation can be made if the
      null hypothesis of equal arithmetic means is to hold true.
    </td>
    <td>
      =STUDENTSTTESTONESAMPLE.DEGREESOFFREEDOM([185, 201, 193, 184, 180, 176,
      193, 182, 197, 204], 200)
    </td>
    <td>3.79663…</td>
  </tr>
  <tr>
    <td>
      STUDENTSTTESTONESAMPLE.PONESIDED(Range, nullHypothesisMean,
      [scale='metric'], [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>Range: Range of cells (A1:A3)
nullHypothesisMean: number
scale: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pOneSided value of studentsTTestOneSample<br>
	  Statistical tests - parametric: Computes
      Student’s one sample t-test for the values of a variable given by column.
      It examines if the arithmetic mean of a sample column is equal to the
      predefined or suspected arithmetic mean nullHypothesisMean. This method
      returns the associated t-statistic, the degrees of freedom and both one-
      and two-sided probabilities that the given observation can be made if the
      null hypothesis of equal arithmetic means is to hold true.
    </td>
    <td>
      =STUDENTSTTESTONESAMPLE.PONESIDED([185, 201, 193, 184, 180, 176, 193, 182,
      197, 204], 200)
    </td>
    <td>9</td>
  </tr>
  <tr>
    <td>
      STUDENTSTTESTONESAMPLE.PTWOSIDED(Range, nullHypothesisMean,
      [scale='metric'], [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
<code>Range: Range of cells (A1:A3)
nullHypothesisMean: number
scale: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pTwoSided value of studentsTTestOneSample<br>
	  Statistical tests - parametric: Computes
      Student’s one sample t-test for the values of a variable given by column.
      It examines if the arithmetic mean of a sample column is equal to the
      predefined or suspected arithmetic mean nullHypothesisMean. This method
      returns the associated t-statistic, the degrees of freedom and both one-
      and two-sided probabilities that the given observation can be made if the
      null hypothesis of equal arithmetic means is to hold true.
    </td>
    <td>
      =STUDENTSTTESTONESAMPLE.PTWOSIDED([185, 201, 193, 184, 180, 176, 193, 182,
      197, 204], 200)
    </td>
    <td>0</td>
  </tr>
  <tr>
    <td>
      STUDENTSTTESTTWOSAMPLES.TSTATISTIC(firstColumn: Range, secondColumn:
      Range, [nullHypothesisDifference=0], [dependent=false],
      [scaleOfFirstColumn='metric'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
nullHypothesisDifference: Optional, Default: 0, Number
Dependant: Optional, Default false, Boolean
scaleOfFirstColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return tStatistic value of studentsTTestTwoSamples<br>
	  Statistical tests - parametric: Computes
      Student’s two sample t-test for the values of two variables given by
      firstColumn and secondColumn. It examines if the arithmetic means of these
      samples are equal to each other or, in general, that their difference is
      equal to nullHypothesisDifference (default is 0). This test distinguishes
      between dependent and independent samples as controlled by dependent. A
      dependent sample is characterised by repeated measures (e.g. samples on
      the same subjects before and after a an intervention) or when two samples
      have been paired (e.g. cases and controls in a study). This method returns
      the associated t-statistic, the degrees of freedom and both one- and
      two-sided probabilities that the given observation can be made if the null
      hypothesis of equal arithmetic means/a given difference
      nullHypothesisDifference of their arithmetic means is to hold true. If
      dependent is set to true, missing values will be discarded and their
      amount will also be returned.
    </td>
    <td>
      =STUDENTSTTESTTWOSAMPLES.TSTATISTIC([204, 212, 199, 209, 191, 190, 223,
      185, 206, 212],[189, 199, 191, 182, 176, 180, 220, 182, 194, 216],0,TRUE)
    </td>
    <td>0.00211…</td>
  </tr>
  <tr>
    <td>
      STUDENTSTTESTTWOSAMPLES.DEGREESOFFREEDOM(firstColumn: Range, secondColumn:
      Range, [nullHypothesisDifference=0], [dependent=false],
      [scaleOfFirstColumn='metric'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
nullHypothesisDifference: Optional, Default: 0, Number
Dependant: Optional, Default false, Boolean
scaleOfFirstColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return degreesOfFreedom value of studentsTTestTwoSamples<br>
	  Statistical tests - parametric: Computes
      Student’s two sample t-test for the values of two variables given by
      firstColumn and secondColumn. It examines if the arithmetic means of these
      samples are equal to each other or, in general, that their difference is
      equal to nullHypothesisDifference (default is 0). This test distinguishes
      between dependent and independent samples as controlled by dependent. A
      dependent sample is characterised by repeated measures (e.g. samples on
      the same subjects before and after a an intervention) or when two samples
      have been paired (e.g. cases and controls in a study). This method returns
      the associated t-statistic, the degrees of freedom and both one- and
      two-sided probabilities that the given observation can be made if the null
      hypothesis of equal arithmetic means/a given difference
      nullHypothesisDifference of their arithmetic means is to hold true. If
      dependent is set to true, missing values will be discarded and their
      amount will also be returned.
    </td>
    <td>
      =STUDENTSTTESTTWOSAMPLES.DEGREESOFFREEDOM([204, 212, 199, 209, 191, 190,
      223, 185, 206, 212],[189, 199, 191, 182, 176, 180, 220, 182, 194,
      216],0,TRUE)
    </td>
    <td>0.00423…</td>
  </tr>
  <tr>
    <td>
      STUDENTSTTESTTWOSAMPLES.MISSINGS(firstColumn: Range, secondColumn: Range,
      [nullHypothesisDifference=0], [dependent=false],
      [scaleOfFirstColumn='metric'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
nullHypothesisDifference: Optional, Default: 0, Number
Dependant: Optional, Default false, Boolean
scaleOfFirstColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return missings value of studentsTTestTwoSamples<br>
	  Statistical tests - parametric: Computes
      Student’s two sample t-test for the values of two variables given by
      firstColumn and secondColumn. It examines if the arithmetic means of these
      samples are equal to each other or, in general, that their difference is
      equal to nullHypothesisDifference (default is 0). This test distinguishes
      between dependent and independent samples as controlled by dependent. A
      dependent sample is characterised by repeated measures (e.g. samples on
      the same subjects before and after a an intervention) or when two samples
      have been paired (e.g. cases and controls in a study). This method returns
      the associated t-statistic, the degrees of freedom and both one- and
      two-sided probabilities that the given observation can be made if the null
      hypothesis of equal arithmetic means/a given difference
      nullHypothesisDifference of their arithmetic means is to hold true. If
      dependent is set to true, missing values will be discarded and their
      amount will also be returned.
    </td>
    <td>
      =STUDENTSTTESTTWOSAMPLES.MISSINGS([204, 212, 199, 209, 191, 190, 223, 185,
      206, 212],[189, 199, 191, 182, 176, 180, 220, 182, 194, 216],0,TRUE)
    </td>
    <td>8</td>
  </tr>
  <tr>
    <td>
      STUDENTSTTESTTWOSAMPLES.PONESIDED(firstColumn: Range, secondColumn: Range,
      [nullHypothesisDifference=0], [dependent=false], [scaleOfFirstColumn],
      [scaleOfSecondColumn], [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
nullHypothesisDifference: Optional, Default: 0, Number
Dependant: Optional, Default false, Boolean
scaleOfFirstColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pOneSided value of studentsTTestTwoSamples<br>
	  Statistical tests - parametric: Computes
      Student’s two sample t-test for the values of two variables given by
      firstColumn and secondColumn. It examines if the arithmetic means of these
      samples are equal to each other or, in general, that their difference is
      equal to nullHypothesisDifference (default is 0). This test distinguishes
      between dependent and independent samples as controlled by dependent. A
      dependent sample is characterised by repeated measures (e.g. samples on
      the same subjects before and after a an intervention) or when two samples
      have been paired (e.g. cases and controls in a study). This method returns
      the associated t-statistic, the degrees of freedom and both one- and
      two-sided probabilities that the given observation can be made if the null
      hypothesis of equal arithmetic means/a given difference
      nullHypothesisDifference of their arithmetic means is to hold true. If
      dependent is set to true, missing values will be discarded and their
      amount will also be returned.
    </td>
    <td>
      =STUDENTSTTESTTWOSAMPLES.PONESIDED([204, 212, 199, 209, 191, 190, 223,
      185, 206, 212],[189, 199, 191, 182, 176, 180, 220, 182, 194, 216],0,TRUE)
    </td>
    <td>0.10557…</td>
  </tr>
  <tr>
    <td>
      STUDENTSTTESTTWOSAMPLES.PTWOSIDED(firstColumn: Range, secondColumn: Range,
      [nullHypothesisDifference=0], [dependent=false],
      [scaleOfFirstColumn='metric'], [scaleOfSecondColumn='metric'],
      [epsilon=0.00001], [spougeConstant=40])
    </td>
    <td>
     <code>firstColumn Range: Range of cells (A1:A3)
secondColumn Range: Range of cells (B1:B3), Need same size of firstColumn
nullHypothesisDifference: Optional, Default: 0, Number
Dependant: Optional, Default false, Boolean
scaleOfFirstColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
scaleOfSecondColumn: Optional, Default: metric, Scale values available : nominal, ordinal, interval, metric, Cf Setting Scale
Epsilon: Optional, Default: 0.00001, Cf Settings
spougeConstant: Optional, Default: 40, Cf Settings</code></td>
<td>
      Return pTwoSided value of studentsTTestTwoSamples<br>
	  Statistical tests - parametric: Computes
      Student’s two sample t-test for the values of two variables given by
      firstColumn and secondColumn. It examines if the arithmetic means of these
      samples are equal to each other or, in general, that their difference is
      equal to nullHypothesisDifference (default is 0). This test distinguishes
      between dependent and independent samples as controlled by dependent. A
      dependent sample is characterised by repeated measures (e.g. samples on
      the same subjects before and after a an intervention) or when two samples
      have been paired (e.g. cases and controls in a study). This method returns
      the associated t-statistic, the degrees of freedom and both one- and
      two-sided probabilities that the given observation can be made if the null
      hypothesis of equal arithmetic means/a given difference
      nullHypothesisDifference of their arithmetic means is to hold true. If
      dependent is set to true, missing values will be discarded and their
      amount will also be returned.
    </td>
    <td>
      =STUDENTSTTESTTWOSAMPLES.PTWOSIDED([204, 212, 199, 209, 191, 190, 223,
      185, 206, 212],[189, 199, 191, 182, 176, 180, 220, 182, 194, 216],0,TRUE)
    </td>
    <td></td>
  </tr>
  <tr>
    <td>ANOVA.FSCORE(Range 1, Range 2, ..., Range n)</td>
    <td>
    <code>Range: Range of cells (A1:A3)</code></td>
<td>
    Returns the f-score of an ANOVA on the arrays (Range).</td>
    <td>=ANOVA.FSCORE([1,2], [3,4])</td>
    <td></td>
  </tr>
  <tr>
    <td>ANOVA.FTEST(Range 1, Range 2, ..., Range n)</td>
    <td>
    <code>Range: Range of cells (A1:A3)</code></td>
<td>
      Returns the p-value of the f-statistic from the ANOVA test on the arrays
      (Range).
    </td>
    <td>=ANOVA.FTEST([1,2], [3,4])</td>
    <td></td>
  </tr>
</table>




### Scale options :
* SCALE.NOMINAL()
* SCALE.ORDINAL()
* SCALE.INTERVAL()
* SCALE.METRIC()

### [Scales of measure](https://thisancog.github.io/statistics.js/index.html#scalesofmeasure)

Statistical variables are usually distinguished by there scale of measure. A scale of measure describes the nature of the data assigned to a variable and thus permits (and forbids) how the variable can be manipulated and treated by statistical methods. It is highly encouraged to declare the scale of measure for each variable, as statistics.js will prevent any methods that are not valid for a given variable based on its scale of measurement. ([see above](https://thisancog.github.io/statistics.js/index.html#enteringdata) on how to define a variable’s scale of measure). [More info on level of measurement](https://en.wikipedia.org/wiki/Level_of_measurement)

According to Stanley Smith Stevens’ typology, scales of measure can be ordered by their level of sophisticiation where a given scale inherits all the valid methods from its precursor and adds new features:
`nominal scale`: This scale allows for classification only. The possible values are all distinct and mutually exclusive, can not be ordered or quantified. Therefore, values allow only for equality, not for comparison, can not be summed, substracted, multiplied or divided. The [mode](https://thisancog.github.io/statistics.js/inc/measures.html#median) – the most common value – can be computed. A nominal variable that has only two values is also called dichotomous. Examples: gender, nationality, genre.
`ordinal scale`: This scale introduces order in the form of ranks but does not account for the amount of difference between two given values. Values can be compared and sorted, but not summed, substracted, multiplied or divided. The [median](https://thisancog.github.io/statistics.js/inc/measures.html#median) – the middle rank – can be computed. Some dichotomous variables can be on the ordinal scale if there is a sense of order, such as "guilty"/ "not guilty". Non-dichotomous examples include the Likert scale for measuring the level of agreement ("disagree", "somewhat disagree", "neutral", "somewhat agree", "agree") or school grades (where technically the difference between two values is not defined but often the [arithmetic mean](https://thisancog.github.io/statistics.js/inc/measures.html#arithmeticmean) is calculated anyway).
`interval scale`: This scale extends the ordinal scale by defining the amount of difference between two given values, e.g. the base metric upon which the space of all valid values is constructed. It introduces addition and subtraction, but does not allow for multiplication nor division as it lacks a meaningful, natural zero. For example, on the Celsius temperature scale, it is not meaningful to say that 30°C is twice as hot as 15°C. On the interval scale, the [arithmetic mean](https://thisancog.github.io/statistics.js/inc/measures.html#arithmeticmean) and the [standard deviation](https://thisancog.github.io/statistics.js/inc/measures.html#standarddeviation) can be determined. Examples: temperature on the Celsius scale (0°C is an arbitrary zero, whereas 0°K is a natural zero), percentage, location in space.
`metric scale`: This scale extends the interval scale by defining a meaningful zero and therefore permits multiplication and division. The [geometric](https://thisancog.github.io/statistics.js/inc/measures.html#geometricmean) and the [harmonic mean](https://thisancog.github.io/statistics.js/inc/measures.html#harmonicmean) are introduced on this scale. Examples: mass, length, concentration of a chemical compound.

### [Settings](https://thisancog.github.io/statistics.js/index.html#settings)

There are several settings you can adjust in order to change the behaviour of the library. You can pass one or several of them as an object upon initialisation.
`epsilon` (default: 0.00001): The calculation of some statistical methods would progress forever, however for computational means a stopping variable epsilon is introduced. It’s value is used as the boundary until where a iterative method will be executed. Generally, smaller values give more precision and result in longer computation times.
excludeColumns (default: ["ID", "id"]): Accepts an array of strings that are names of the columns to ignore when assigning a scale of measure.
`spougeConstant` (default: 40): Defines the constant a in Spouge’s approximation of the [gamma function](https://thisancog.github.io/statistics.js/inc/algebra.html#gamma).

More information about arguments in formula : https://thisancog.github.io/statistics.js
# Copyright and license

Copyright [GBonnaire.fr](https://www.gbonnaire.fr) and Code released under the commercial License. This plugin required license of [Repo.gbonnaire.fr](https://repo.gbonnaire.fr)