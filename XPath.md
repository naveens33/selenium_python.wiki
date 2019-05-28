XPath is defined as XML path. It is a syntax or language for finding any element on the web page using XML path expression. XPath is used to find the location of any element on a webpage using HTML DOM structure.

## Types of X-path

### Absolute XPath:

* It is a direct way to locate an element.
* It is very brittle.
* Starts with single slash “/” that means starting to search from the root.

`/html/body/div[1]/p/div[2]/div/div[2]/div/div/h2[1]`

### Relative XPath

* Starts from the middle of the HTML DOM.
* Starts with a double slash “//” that means it can start to search anywhere in the DOM structure.
* Shorter than Absolute XPath.
* Less fragile.

`//input[@id='searchTerm']`

## Basic XPath:

* //elementname[@attributename='value']

`//select[@id='tf_fromAccountId']`

* //*[@attributename='value']

  (*) - any element which match this condition

`//*[@id='tf_fromAccountId']`

## Contains()

Contains() is a method used in XPath expression. It is used when the value of any attribute changes dynamically and it partially compare the value

* //elementname[contains(@attribute,'value')] 
  '<input id='tf_account_12343843578457549545897354789123' />

`//input[contains(@id,'tf_account_')]`


