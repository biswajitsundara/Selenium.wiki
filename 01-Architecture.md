There are four components of selenium webdriver architecture.

## Language Bindings
The code uses WebDriver client. Selenium Supports different languages like Java, Ruby, Python, C# etc. 
* First thing we have to choose which language we are going to use. 
* For example if we are going to use Java language then we will write code in Java & use SeleniumWebDriver for Java. 
* If we go to the selenium official website, we will see the WebDriver jar is available for different languages. 
* We can download the language specific webdriver and develop codes using that particular language.

![](https://github.com/biswajitsundara/Selenium/blob/main/wdriverarch.png)
## JSON Wire Protocol
JSON stands for JavaScript Object Notation. It is used to transfer data between a server and a client on the web. 
* JSON uses REST API. 
* The WebDriver is the client and the the browser drivers are servers so when we execute a script, commands are sent to the browserdriver and response is received, that communication is established by JSON wire protocol.
* It is used to transfer data between a server and a client on the web. JSON Wire Protocol is a REST API that transfers the information between HTTP server. Each BrowserDriver (such as FirefoxDriver, ChromeDriver etc.,) has its own HTTP server.