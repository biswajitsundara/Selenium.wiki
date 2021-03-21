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

* The WebDriver is the client and the the browser drivers are servers.
* So when we execute a script, commands are sent to the `browserdriver` and response is received
* This communication is established by JSON wire protocol.
* It is used to transfer data between a server and a client on the web. 
* JSON Wire Protocol is a REST API that transfers the information between HTTP server
* Each BrowserDriver (such as FirefoxDriver, ChromeDriver etc.) has its own HTTP server.

## Browser's WebDriver
Selenium supports most of the browsers like - GoogleChrome, Firefox, InternetExplorer, Safari etc. 
* The "browser's webdriver" in that graph is a binary (a program) - the "geckodriver" for Firefox (with ".exe" on Windows), "chromedriver", "safaridriver", "edgedriver.exe" (it always is with ".exe" )
* It acts as a proxy - on one side accepting and understanding the commands in the webdriver protocol, on the other - knowing how to communicate with the browser.
* Each browser contains separate browser driver. Browser drivers communicate with respective browser without revealing the internal logic of browser’s functionality. When a browser driver is received any command then that command will be executed on the respective browser and the response will go back in the form of HTTP response..
* The webdriver is always an HTTP server - all commands are encapsulated in HTTP, with the usual methods get/post/delete/put (close, if not the same as a regular REST). It implements the webdriver protocol, so clients (selenium & co) have a well defined API to communicate with it. Thus it can also be referred as the "webdriver server" - it listens for commands, proxies them to the browser, and returns responses to the client.
* Being a server, it binds & listens on a random network port - on your local machine, or on a remote one. If you are running locally, this is the reason its binary must be in your path variable - upon initialization Selenium starts it (so it must be able to find it) and gets the network port it is listening on (for further communication). If you're using a remote connection, you must either a) know the IP:port of the remote webdriver server, or b) use a "Selenium Hub", which tracks this information under its domain, and shares it with you.