XPath stands for XML path. It helps to identify elements by navigating through the HTML structure of the page.
* This is one of the most commonly used locator strategy in Selenium.
* This locator finds the location of the element using HTML DOM structure. 
* There are two types of XPaths : `Absolute` & `Relative`

## XPath Syntax
Syntax - `//tagname[@attribute='value']`

* // : Selects current node.
* Tagname: Tagname of the particular node.
* @: Select attribute.
* Attribute: Attribute name of the node.
* Value: Value of the attribute.
* x-path index always starts from 1.

**Example**
<pre>//a[@href="abc.com"]
//input[@id='name']
//img[@alt='some text']
</pre>

 
## Absolute XPaths
* It is the direct way to find the element
* The disadvantage of the absolute XPath is that if there are any changes made in the path of the element then that XPath gets failed. 
* The key characteristic of XPath is that it begins with the single forward slash(/) ,which means you can select the element from the root node.
* Example: html/body/div[1]/section/div[1]/div/div/div/div[1]/div/div/div/div/div[3]/div[1]/div/h4[1]/b
* Follow the below approach to find the absolute xpath
* Right click on element -> Inspect element -> Highlight to the code in the DOM. Then right click -> copy -> copy x path

## When to use Xpath locator?
* If you can't identify element perfectly with CSS and other locators. Go for Xpath
* If you want to find complex locators, go for xpath
* If you want to locate an element based on neighboring element, go for Xpath
* If you want to pick an element based on text, attribute, multiple attributes.. go for XPath again.
* If you want to find, element inside another element inside another, go for Xpath.

## Relative x-path
For Relative Xpath the path starts from the middle of the HTML DOM structure. 
* It starts with the double forward slash (//)
* which means it can search the element anywhere at the webpage. 
* You can start from the middle of the HTML DOM structure and no need to write long xpath. 
* Relative x paths are either attribute based or text based.
* Example - `//*[@class='featured-box']//*[text()='Testing']`

## Relative XPath Types
* Basic Relative (use id, class, name etc)
* Contains (Partial Relative XPath)
* Starts-With (Partial Relative XPath)
* Ends-With  (Partial Relative XPath)
* TextBased XPath  'text() '
* And-OR (Multiple XPaths)

## Basic relative Xpath
XPath expression select nodes or list of nodes on the basis of attributes like ID , Name, Classname, etc. 
* From the XML document as illustrated below.
* Syntax:      `//tagname[@attribute='atribute value']`
* Example:     `//input[@name='uid']`

Some more examples
<pre>
Xpath=//input[@type='text']				
Xpath=//label[@id='username']
Xpath=//input[@value='RESET']
Xpath=//*[@class='barone']
Xpath=//a[@href='http://demo.gman.com/']
Xpath=//img[@src='//cdn.gman.com/images/home/java.png']
</pre>


## XPath using Contains()
Contains() is a method used in XPath expression. 
* It is used when the value of any attribute changes dynamically, for example, login information. 
* The contain feature has an ability to find the element with partial text as shown in below example. 
* In this example, we tried to identify the element by just using partial text value of the attribute. 
* Syntax: `//*[contains(@locator, 'string']`

**Example**
<pre>
&lt;td&gt;&lt;input type ="submit" name ="btnLogin" value ="LOGIN"&gt;
&lt;input type ="reset" name ="btnReset" value ="RESET"&gt;&lt;/td&gt;

Complete value of 'name' is 'btnLogin' but using only partial value 'btn'. 
Xpath=.//*[contains(@name,'btn')]
This will select two nodes. We need to specify the index.
</pre>

**More Examples**
<pre>
Xpath=//*[contains(@id,'message')]	
Xpath=//*[contains(text(),'here')]
Xpath=//*[contains(@href,'guru99.com')]	
</pre>



## Note
* Partial x path is a technique where we can locate element with a portion of the values. It uses functions like starts-with & contains.