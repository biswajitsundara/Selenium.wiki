This is a basic program that will search `Selenium` in google.com and then validate if the search page is opened.
<pre>
import org.openqa.selenium.Keys;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class BrowserTitle {

  public static void main(String[] args) {

     System.setProperty("webdriver.chrome.driver", "./drivers/chromedriver.exe");
     WebDriver driver = new ChromeDriver();

     driver.get("http://www.google.com");
     driver.manage().window().maximize();
     WebElement search = driver.findElementById("lst-ib");
     search.sendKeys("Selenium", Keys.ENTER);

     driver.findElementByLinkText("Selenium - Web Browser Automation").click();

     String expectedtitle="Selenium - Web Browser Automation";
     String actualtitle= driver.getTitle();

     if (actualtitle.contentEquals(expectedtitle)){
        System.out.println("Test Passed!");
     }
   else{
        System.out.println("Test Failed");
     }
 
   }
}
</pre>


## Importing packages
* The WebDriver interface which is required to instantiate a new web browser comes from `import org.openqa.selenium.WebDriver`
* References the ChromeDriver class that is required instantiate a Chrome specific driver on the browser instance instantiated using WebDriver interface. `import org.openqa.selenium.chrome.ChromeDriver;`
import org.openqa.selenium.WebElement 
References to the WebElement class which is required to instantiate a new web element.

As and when our project would grow, it is evident and logical that we might have to introduce several other packages for more complex and distinct functionalities like excel manipulations, database connectivity, logging, assertions etc.
Object Instantiation
WebDriver driver = new ChromeDriver(); We create a reference variable for WebDriver interface and instantiate it using ChromeDriver class. A default Chrome profile will be launched which means that no extensions and plugins would be loaded with the Chrome instance and that it runs in the safe mode. When a webdriver object is instantiated; as this one here is a local server, the instantiation process goes through the local steps described earlier - the "webdriver server" is ran, its port is now known (and stored in the object) and communication can start. One more thing to note here, when we Instantiate the driver object, a session id is created and attached to it. This helps in parallel execution. For example - The below code

    //First session of WebDriver
    WebDriver driver = new FirefoxDriver();
    //Goto google site
    driver.get("https://www.google.com/");
    
    //Second session of WebDriver
    WebDriver driver2 = new FirefoxDriver();
    //Goto google site
    driver2.get("https://www.google.com/");

## Launching the Web browser
driver.get("http://www.google.com"); A get() method is called on the WebDriver instance to launch a fresh web browser instance. The string character sequence passed as a parameter into the get() method redirects the launched web browser instance to the application URL. The get() method is available in RemoteWebDriver class that implements WebDriver, JavascriptExecutor interfaces

<pre>public void get(String url) 
{
    execute(DriverCommand.GET, ImmutableMap.of("url", url));
}
</pre>


## Maximize Browser Window
driver.manage().window().maximize(); The maximize() method is used to maximize the browser window soon after it is re-directed to the application URL.

The manage() method is available in RemoteWebDriver class.

public Options manage() 
{
    return new RemoteWebDriverOptions();
}
If you notice the manage method returns webdriver options. In the WebDriverOptions we have window method.
Window window();
Then if we check WebDriver$window. The maximize method exists there which does a Fullscreen the current window if it is not already fullscreen
void maximize();
WebElement Instantiation
WebElement search = driver.findElementById("lst-ib"); In the above statement, we instantiate the WebElement reference with the help of findElementById("lst-ib").Thus, ‘search’ can be used to reference the google search textbox on the user interface every time we want to perform some action on it.

in the code uses the selenium method to locate a particular element in the page. Under the hood, the library sends a POST http request to the webdriver server, to locate the element. Why POST? Because once successfully found, the server assigns an internal id to it, which will be used from then on; and returns the id to the client, which stores it as a property of the element object. How does the webdriver server locate that element? No how - it communcates with the browser, through the propriatory protocol, saying "Hey, using your rendering and evaluation engine, find an element in the DOM that matches this CSS selector, and give me a reference we both can reuse in the future.". So it is the browser that does the work, the webdriver server just proxies the communication.

The findElement method is defined in search context interface and the implementation is in RemoteWebDriver class.

public WebElement findElementById(String using) 
{
    return findElement("id", using);
}

## Get Title
The getTitle() method returns the title of the window. What happens at this point: selenium java binding matches this command to the getTitle in its common interface; then it matches that to a webdriver protocol command - it's of a GET type, and the parameters for it are this and that. It opens a network connection to "localhost:the_know_port", to this endpoint:
GET /session/2cce72b7-c748-48bc-b350-6dd6730b5a69/element/5/text

The first "random" string is the session id - a webdriver server can be used by many clients, yours is established and stored. The second parameter is the element's id, established in Then comes "text" - the subresource you are requesting, one of the element's supported ones. And this is the infamous webdriver protocol/API - the knowledge of specific access schemes (you can get the "text" of an established element, in a session) and flow (you must first establish a shared session, then a reference to an element, so finally to get "text").

After that the webdriver server makes the browser get the info from its DOM ("the magic"), and sends it back to the client (the selenium instance) on the wire:

{"sessionId":"2cce72b7-c748-48bc-b350-6dd6730b5a69","status":0,"value":"My awesome text!"}

Your selenium instance was waiting for the response, gets and parses the info from the payload, and returns the value to your code - the variable the_text now has the value "My awesome text!".

And - done, the cycle code -> webdriver client -> webdriver server -> browser -> webdriver server -> webdriver client -> code is now complete.


## NOTE
The element reference is the actual reason for the dreaded StaleElementReferenceException: all three - the client, the webdriver server, and the browser, hold a refence to an element in the DOM. But at a particular moment in time, a 3rd party - a javascript code running in the browser, changes/removes the element, blissfully unaware something has a reference it now invalidates

The next time the client tries to interact with the reference, through the webdriver server, in the browser - the element is no longer there. Naturally, the interaction fails, the failure goes back upstream to the client and surfaces with the exception; its text message is "Element is no longer attached to the DOM"