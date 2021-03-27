Selenium uses locators to find elements of the webpage that it needs to interact with. 
* In Automation testing we need to operate on web elements such as Enter data to an input box, click a button etc. 
* So before performing any action we need to first locate the element, where is it on the page?
* Selenium can perform action on only one web element at a time, so we need to uniquely identify the web element.
* Selenium provides number of locators to locate web elements

## Locator Types
There are 8 types of Locators in Selenium.
* ID
* Name
* Class
* Link Text
* Partial Link Text
* Tag Name
* CSS Selector
* XPath

## How to identify locators on browser?
* Open google site -  https://www.google.com/ in chrome browser
* Right click  on the search box
* Inspect  --- it will open the code. You can review what is available that we can use as locator
* On some websites, right click doesn’t work, press F12 in chrome browser
* Based on the type of element, we need to perform action, 
* if it is a text box we need to send some text, if it is a button, we need to click etc.
* ele.sendKeys("Biswajit Sundara");

## ID Locator
Ids are the most preferred way to locate elements on a page.
* Because `id` is supposed to be unique which makes ids a very faster and reliable way to locate elements.
* The first element with the id attribute value matching the location will be returned. 
* If no element has a matching id attribute, a `NoSuchElementException` will be raised
* Always use `id` locator if it is available.
* If you see `id` contains numbers and it changes in different browsers, don't use it. 
* Though it's a great locator, it is not realistic for all objects on a page to have ids. 
* Some cases developers make the ids non unique or auto-generate the ids, in these cases don't use this locator

**DOM**
<pre>
&lt;form name="loginForm"&gt;Login 
 Username: &lt;input id="username" type="text" name="login" /&gt;
 Password: &lt;input id="password" type="password" name="password" /&gt;
&lt;input type="submit" name="signin" value="SignIn" /&gt;&lt;/form&gt;
</pre>

**Inspect locators**
<pre>
We can easily choose the element with the help of ID locator from the above example:
id = "username"
id = "password"
</pre>

**Using in Selenium**
<pre>
WebElement elementUsername = driver.findElement(By.id("username"));
WebElement elementPassword = driver.findElement(By.id("password"));
</pre>

## Name Locator
This is also an efficient way to locate an element  with name attribute
* After Ids give it your second preference 
* With this strategy, the first element with the name attribute value matching the location will be returned. 
* If no element has a matching name attribute, a  NoSuchElementException will be raised.
* The name should be unique. If there are two names then selenium will take the first one.
* Use this when there's no id available or if we can't use the id

**DOM**
<pre>
&lt;form name="loginForm"&gt;Login 
 Username: &lt;input id="username" type="text" name="login" /&gt;
 Password: &lt;input id="password" type="password" name="password" /&gt;
&lt;input type="submit" name="signin" value="SignIn" /&gt;&lt;/form&gt;
</pre>

**Inspect locators**
<pre>
We can easily choose the element with the help of ID locator from the above example:
name = "login"
name = "password"
</pre>

**Using in Selenium**
<pre>
WebElement elementUsername = driver.findElement(By.name("login"));
WebElement elementPassword = driver.findElement(By.name("password"));
</pre>

## Link Text Locator
Locate by the value of the text of the hyperlink. 
* If the element starts with anchor tag <a> then use this.  
* Use this when you know link text used within an anchor tag. 
* Links always starts with anchor tag <a> 
* When you interact with links, use the 'link text'

**DOM**
<pre>
&lt;a href="link.html"&gt;Name of the Link&lt;/a&gt;
</pre>

**Inspect locators**
<pre>
To click this hyperlink using the anchor tag’s text, you can use the link locator:
link="Name of the Link"
</pre>

**Using in Selenium**
<pre>
WebElement element=driver.findElement(By.linkText("Name of the Link"));
</pre>

## Partial Link Text Locator
* It is same as the link text locators but instead of full text we can use partial text.
* Some situations, we may need to find links by a portion of the text in a Link Text element. 
* In such situations, we use Partial Link Text to locate elements. 
* In other words Locate by value of the sub-text. 
* If the hyper link text is `Sel Download today`. 
* You can use the partial link as 'Download'

**DOM**
<pre>
&lt;a href="link.html"&gt;Name of the Link&lt;/a&gt;
</pre>

**Inspect locators**
<pre>
To click this hyperlink using the anchor tag's text, instead of the whole link text, we can use sub string 'Name of' to locate the link.
link="Name of"
</pre>

**Using in Selenium**
<pre>
WebElement element=driver.findElement(By.partialLinkText ("Name of"));
</pre>

## Class Name Locator
Class Name locator gives the element which matches the values specified in the attribute name "class". 
* In other words, Locate by the value of "class" name. 
* Don't use this locator if you see blank spaces in the class name.

**DOM**
<pre>
&lt;td&gt;
&lt;input id="email" class="inputtext" type="email" tabindex="1" value="" name="email"&gt;
&lt;/td&gt;
</pre>

**Inspect locators**
<pre>
To enter email address in the input box , we can use the class locator:
Class name="inputtext"
</pre>

**Using in Selenium**
<pre>
findElement(By.className("inputtext"))
</pre>

## Tag Name Locator
Tag Name locator is used to find the elements matching the specified Tag Name. 
* It is very helpful when we want to extract the content within a Tag.
* Syntax - findElement(By.tagName("HTML Tag Name"))
* While using this locator, we need to figure out the HTML tags used for the web elements first. 
* These are html tag names. &lt;a&gt; for link types, &lt;img&gt; for images, &lt;table&gt; for tables.

**Example**
<br>If we want to find the count of all the links on a web page.
<pre>
driver.get("http://www.google.com");
List &lt;WebElement&gt; list = driver.findElements(By.tagName("a"));
System.out.println("Number of links: "+list.size());
</pre>

## CSS Locator
CSS Selector is the combination of an element selector and a selector value which identifies the web element within a web page. 
* The composite of element selector and selector value is known as Selector Pattern. 
* It is often debatable, whether to use XPath or CSS locator. 
* CSS locators give better performance as it directly interacts with DOM. 

## XPath Locator
* Xpath is used to locate a web element based on its XML path. 
* XML stands for Extensible Markup Language and is used to store, organize and transport arbitrary data. 
* It stores data in a key-value pair which is very much similar to HTML tags. 
* Both being the markup languages and since they fall under the same umbrella, xpath can be used to locate HTML elements.
* The fundamental behind locating elements using Xpath is the traversing between various elements across the entire page 
* It enables a user to find an element with the reference of another 

## Difference between findElementById & findElement(By.Id())?
* Both of these methods are from RemoteWebDriver class
* findElement(By.id()) requires you to create your own By.id instance.
* findElementById(String) is a helper function that will generate the By.id instance for you
* It comes down to providing you with the flexibility to choose what you want to keep track of in your tests/framework.
* Do you want to track locators as `Strings` or `By` objects?


<pre>
findElementById("username") 
Here findElementById is a method in Remote WebDriver class
The return type is WebElement
The argument is String
</pre>

<pre>
driver.findElement(By.id(id))
Here findElement is a method in Remote WebDriver class
Return type is WebElement
Argument is object of By class
By is an abstract class
Name, Id, Partial link text etc are the static methods
Since By is an abstract class we don’t need to create objects, we can just call methods using dot operator.
</pre>

## Decide which selector to use in a framework?
It depends on lot of factors. 
* Older version browsers don't support CSS, so you can choose xpath.
* If for a framework, you need to use only one type of locator, then go for x-path as css doesn't have all the advanced locator strategy like xpath axes.
* If you are using IE, then don't use xpath as it will be very slow. Use CSS selector instead, it will be faster.
* Avoid saving selectors as string, instead save them off as "By" objects, this makes it easier to maintain/operate. 
* Beware browser tools that create CSS and/or XPath for you Programmatically generated selectors are typically very fragile.
* A locator should not get effected by changes to its parents. A bad element locator is - /html/body/div/div/div/div/div/div[2]/div/div/div/div/div[2]/div/span
* We don’t need to check each and every property of an element. Checking for these additional attributes would make the code brittle. 
* If one of these irrelevant properties changes, the element locator will stop working. 
* For example just check here by class menu-item-active `<div class="menu-item menu-item-active accordion">`
