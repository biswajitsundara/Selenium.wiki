CSS selector is a locator using which we can locate elements on webpage. 
* This is the combination of an element selector and a selector value which identifies the web element within a web page. 
* CSS Selector and Xpath are very much similar and the only difference in their construction protocol. 
* Like Xpath, CSS selector can also locate web elements having no ID, class or Name.

## When to use CSS Selector Locator?
When we don't have an option to choose Id or Name, we should prefer using CSS locators as the best alternative. 
* CSS is `Cascading Style Sheets` and it is defined to display HTML in structured and colorful styles are applied to webpage.
* Selectors are patterns that match against elements in a tree, and as such form one of several technologies that can be used to select nodes in an XML document

## What are the advantages of using CSS Selector?
* CSS has more Advantage than Xpath
* CSS is much more faster and simpler than the Xpath.
* In IE Xpath works very slow, where as Css works faster when compared to Xpath.
* This is more readable.

## Different types of CSS Locator?
* ID
* Class
* Attribute
* Multiple Attribute
* Contains (substring)
* Starts-with (prefix)
* End-with (suffix)
* Inner Text (doesn’t work in WD)

## 1. CSS Selector: ID
* Syntax:  `htmltag#Value of ID` attribute
* HTML tag – It is the tag which is used to denote the web element which we want to access.
* `#` – The hash sign is used to symbolize ID attribute. It is mandatory to use hash sign if ID attribute is being used to create CSS Selector.
* Value of ID attribute – It is the value of an ID attribute which is being accessed.
* The value of ID is always preceded by a hash sign.

**Example**
<pre>
&lt;input type="text" class="form-text-input" id="usernameOrEmail" name="usernameOrEmail" value=""&gt;

  * tagname#id
  * tagname= input
  * id= 'usernameOrEmail'

WebElement username = driver.findElementByCssSelector("input#usernameOrEmail");
username.sendKeys("def@gmail.com");
</pre>	 

## 2. CSS Selector: Class
* Syntax: `htmltag.Class` attribute
* The dot sign is used to symbolize Class attribute. 
* It is mandatory to use dot sign if a Class attribute is being used to create CSS Selector.

**Example**
<pre>
&lt;input type="text" class="form-text-input" id="usernameOrEmail" name="usernameOrEmail" value=""&gt;
     * tagname.classname
     * tagname= input
     * class name= 'form-text-input'
WebElement username = driver.findElementByCssSelector("input.form-text-input");
username.sendKeys("ghi@gmail.com");
</pre>

## 3. CSS Selector: Attribute
* Syntax `htmltag[attribute=Value of attribute]`
* Attribute – It is the attribute we want to use to create CSS Selector. It can be value, type, name etc. 
* It is recommended to choose an attribute whose value uniquely identifies the web element.
* Value of attribute – It is the value of an attribute which is being accessed.

**Example**
<pre>
&lt;input type="text" class="form-text-input" id="usernameOrEmail" name="usernameOrEmail" value=""&gt;
     * tagname= input
     * attribute=id
     * value= 'usernameOrEmail' 
WebElement username = driver.findElementByCssSelector("input[id='usernameOrEmail']");
username.sendKeys("abc@gmail.com");
</pre>

## 4. CSS Selector: Multiple Attributes
Syntax- `tagname[attribute1='value1'][attribute2='value2']`

**Example**
<pre>
driver.get("https://login.salesforce.com/?locale=in");
WebElement userName = driver.findElementByCssSelector("input[id='username'][name='username']");
userName.sendKeys("abc@gmail.com");
</pre>

## 5. Selector: Contains
In CSS we will use * symbol to check particular attribute contains that value or not
* Syntax- tagname[attribute*='value']
* It will partially check if link title contains "Password lost" if yes then it will match.

**Example**
<pre>
driver.get("https://login.salesforce.com/?locale=in");
WebElement link = driver.findElementByCssSelector("a[id*='word'");
link.click();
</pre>

## 6. CSS Selector: Starts-with
* Syntax: tagname[attribute^='&lt;string&gt;']

**Example**
<pre>
&lt;input type="text" class="form-text-input" id="usernameOrEmail" name="usernameOrEmail" value=""&gt;
    * tagname[attribute^='&lt;string&gt;']
    * tagname= input
    * attribute=id 
    * string=user (we are giving partial string instead of usernameOrEmail)

WebElement username = driver.findElementByCssSelector("input[id^='user']");
username.sendKeys("mno@gmail.com");
</pre> 

## 7. CSS Selector: Ends-with
Syntax: `tagname[attribute$='<string>']`

<pre>
&lt;input type="text" class="form-text-input" id="usernameOrEmail" name="usernameOrEmail" value=""&gt;
	 * tagname[attribute$='&lt;string&gt;']
	 * tagname= input
	 * attribute=id 
	 * string=user (we are giving partial string instead of usernameOrEmail)
WebElement username = driver.findElementByCssSelector("input[id$='Email']");
username.sendKeys("pqrs@gmail.com");
</pre> 

## 8. CSS Selector: Inner Text
Inner Text is the text between the tags. 
* For example, if the link text is "Forgot your password" 
* Then it's an inner text between anchor tags. 
* &lt;a href=”abc.html"&gt;Forgot your password?&lt;/a&gt;
* Syntax:  tagname: contains('innertext')
<pre>
WebElement link = driver.findElementByCssSelector("a:contains('Forgot Your Password?')");
   * link.click();
Please note, the contains() method doesn’t work in webDriver. It works in Selenium IDE.
</pre>

## 9. CSS Selector: Direct Child
* A direct child of an element is denoted as "/" in Xpath and ">" in CSS selector. 
* See the example below for a direct child "li" for a "ul" element
* Syntax: `parent node > child node`

<pre>
WebElement parent = driver.findElementByCssSelector("ul#drinks");
System.out.println("The parent is= " +parent.getAttribute("id"));
WebElement child = driver.findElementByCssSelector("ul>li");
System.out.println("The child is = " +child.getText());
</pre>

## 10. CSS Selector: Child or Subchild
* A subchild of an element is denoted as "//" in Xpath and a wehite-space(" ") in CSS selector. 
* See the example below for a child/subchild "li" for a "ul" element:
* Syntax:  `parent_node<space>child_node` 

<pre>
WebElement parent = driver.findElementByCssSelector("ul#drinks");
System.out.println("The parent is= " +parent.getAttribute("id"));
WebElement child = driver.findElementByCssSelector("ul li");
System.out.println("The child is = " +child.getText());
</pre>

## 11. CSS Selector: nth Child
For finding 'nth' child, in Xpath we denote as "[n]" and in CSS we denote as ":nth-of-type(n)". 
<pre>
&lt;ol id="drinks"&gt;
&lt;ol id="drinks"&gt;
&lt;li&gt;Coffee&lt;/li&gt;
  &lt;li&gt;Tea&lt;/li&gt;
  &lt;li&gt;Milk&lt;/li&gt;
  &lt;li&gt;Soup&lt;/li&gt;
  &lt;li&gt;Soft Drinks&lt;/li&gt;
&lt;/ol&gt;
</pre>
* If we want to select the "fifth li element" (Soft Drinks) in this list, `ol#drinks li:nth-of-type(5)`
* If we want to get the "fifth element" only if it is a li element, we can use a filtered nth-child `ul#drinks li:nth-child(5)`
<pre>
WebElement parent = driver.findElementByCssSelector("ul#drinks");
System.out.println("The parent is= " +parent.getAttribute("id"));
WebElement child = driver.findElementByCssSelector("ul#drinks li:nth-of-type(5)");
System.out.println("The 5th child is = " +child.getText());
		
WebElement child1 = driver.findElementByCssSelector("ul#drinks li:nth-child(2)");
System.out.println("The 2nd child is = " +child1.getText());
</pre>

## 12. CSS Selector: Parent
* Parent of an element can be represented as "/.." in Xpath and ":parent" in CSS selectors. 
* For example, if you want to indicate parent of the list item of class 'blue' 
* Syntax: `Locate Element : parent`
<pre>
WebElement parent = driver.findElementByCssSelector("li.blue:parent");
System.out.println("The parent is= " +parent.getAttribute("id"));
</pre>

## 13. CSS Selector: Next Sibling
* Next sibling is nothing but next adjacent element which is inside the same parent on the page. 
* An adjacent sibling combinator selector allows you to select an element that is directly after another specific element. 
* For example, If you want to select the sibling of "li" element with class "blue" which is 'second' list item
* Syntax: `LocateElement + html tag`
<pre>
WebElement fstsib = driver.findElementByCssSelector("li.blue+li");
System.out.println("The 1st sibling is= " +fstsib.getText());

WebElement scndsib = driver.findElementByCssSelector("li.blue+li+li");
System.out.println("The 1st sibling is= " +scndsib.getText());
</pre>
 
Reference: https://www.w3schools.com/cssref/css_selectors.asp