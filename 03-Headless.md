A headless browser is a web-browser without a graphical user interface. 
* Since the browser doesn't load any UI, these are faster than the other browsers. 
* This works same as other browsers like IE, Chrome, Firefox etc. 
* The only difference is UI will not be visible during execution.
* Examples of headless browsers - HtmlUnitDriver (for Java), Ghost, Phantom JS (Java Script), Zombie JS, WatirJS.
* Among these HtmlUnitDriver is the most popular one. 
* PhantomJS was initially popular however the updates didn't come frequently and now days its considered to be dead.

## HTMLUnitDriver

Download the maven dependency for the HtmlUnitDriver or add the Jar file to the project.

<pre>import org.openqa.selenium.By;		
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;	
import org.openqa.selenium.htmlunit.HtmlUnitDriver;		

public class HtmlUnitTest {
	
   public static void main(String[] args) {

// Creating a new instance of the HTML unit driver
WebDriver driver = new HtmlUnitDriver();

// Navigate to Google
driver.get("http://www.google.com");	

System.out.println(driver.getTitle());

// Locate the searchbox using its name
WebElement element = driver.findElement(By.name("q"));	

// Enter a search query
element.sendKeys("Priyanka Chopra");	

// Submit the query. 
// Webdriver searches for the form using the text input element automatically
// No need to locate/find the submit button
element.submit();	

// This code will print the page title
System.out.println("Page title is: " + driver.getTitle());

driver.quit();	
	
   }
}
</pre>

## Notes
Note
* If someone asks, how will you run selenium script without opening the browser, say using headless browser like HtmlUnitDriver.
* Before the HtmlUnitDriver was part of the selenium web driver 
* However after 3.0 HtmlUnitDriver is not part of it and we have to download it separately.
* To download the jar file in google - Type html unit driver jar file download
* Testing happens behind the scene, no browser is launched. We can see the output in console or any html test report.
* Execution of test cases are fast so it increases the performance of the script.
* This is not suitable for Action class - user actions like move to element, right click, double click, drag and drop etc.
* This is not suitable for complex DOMs.
* If there's simple script that we need to execute again and again then we can go for this browser.
* For business application testing usually we don't go for this driver.
* Can we take screen shots in HtmlUnitDriver? Even the UI is not seen, it captures screen shots perfectly fine.