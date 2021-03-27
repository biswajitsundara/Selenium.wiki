There are four components of selenium webdriver architecture.

## Selenium WebDriver Client
This is also called language bindings. This simply means the webdriver API/Jar that we use in our project
* Selenium architecture supports different language bindings like Java, Ruby, Python, C# etc. 
* If we go to the selenium official website, we will see the WebDriver jar is available for different languages.
* First thing we have to choose which language we are going to use. 
* For example if we are going to use Java language then we will write code in `Java` & use `Selenium WebDriver` for Java. 


![](https://github.com/biswajitsundara/Selenium/blob/main/wdriverarch.png)
## JSON Wire Protocol
JSON stands for JavaScript Object Notation. It is used to transfer data between a server and a client on the web. 
* The WebDriver is the client and the the browser drivers are servers.
* So when we execute a script, commands are sent to the `browserdriver` and response is received
* This communication is established by JSON wire protocol.
* WebDriver client uses REST APIs to communicate with the HTTP server
* Each BrowserDriver (such as FirefoxDriver, ChromeDriver etc.) has its own HTTP server.

## Browser's WebDriver
Selenium supports most of the browsers like - GoogleChrome, Firefox, InternetExplorer, Safari etc. 
* The `browser's webdriver` is a binary (a program) E.g the "geckodriver" for Firefox 
* These drivers are the exe files (with `.exe` on Windows)
* Every browser has its own driver like `chromedriver`, `safaridriver`, `edgedriver.exe`
* It acts as a proxy one side accepts commands from webdriver client and other side interacts with the browser.
* on one side accepting and understanding the commands in the webdriver protocol, on the other - knowing how to communicate with the browser.
* Browser drivers communicate with respective browser without revealing the internal logic of browser’s functionality. 
* When a browser driver is received any command then that command will be executed on the respective browser and the response will go back in the form of HTTP response..
* The Browser's webdriver is always an HTTP server and supports all http methods get/post/delete/put
* It implements the webdriver protocol, so clients (selenium team) have a well defined API to communicate with it. 
* Being a server, it binds & listens on a random network port - on your local machine, or on a remote one. 
* If you are running locally, this is the reason its binary must be in your path variable - upon initialization Selenium starts it (so it must be able to find it) and gets the network port it is listening on (for further communication). 
* If you're using a remote connection, you must either a) know the IP:port of the remote webdriver server, or b) use a "Selenium Hub", which tracks this information under its domain, and shares it with you.


## The Browser
* The webdriver server translates it to actual commands to the browser - so it (the browser) interacts with the page, or gets data from it.
*  The flow is always end-to-end (e.g. the browser never communicates directly with your code), and bi-directional. 
* A failure/exception usually goes only upstream to your code. 
* The communication between the webdriver server and the browser is usually binary rpc, and very much browser-specific.
* it uses internal APIs, the webdriver knows the nuts and bolts how to control this particular browser best. 
* Thus the drivers are provided by the browser vendors.
* Please note we need to have the same browser installed in our system of which browser driver we are using. 
* For example if we are using chrome driver then we need to have chromebrowser application installed in our system. 
* Selenium won't install the browser automatically. 
* This is true in all cases, if we are executing scripts at remote server like Grid/CICD then also the browser needs to be available in the server. * The browser & browser driver version should be same (sync) 
* For example if we have chrome browser version 72 then the corresponding browser driver needs to be used, else we will encounter compatibility issues.