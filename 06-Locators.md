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

