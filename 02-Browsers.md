Selenium supports these browsers - Firefox, Internet Explorer, Safari, Opera, Chrome. We can download the webdriver from their official site and use it. For example ChromeDriver can be downloaded from here

Selenium's support to different browser driver's is written in the code. If there's a new browser comes to the market, it will not be supported by Selenium unless the selenium developers make code changes to the selenium-webdriver jar file.

## Firefox
<pre>System.setProperty("webdriver.gecko.driver", "./drivers/geckodriver_64bit.exe");
WebDriver driver = new FirefoxDriver();
</pre>

## Chrome
<pre>System.setProperty("webdriver.chrome.driver", "./drivers/chromedriver.exe");
driver = new ChromeDriver();
</pre>

## Internet Explorer
<pre>String property = System.getProperty("webdriver.ie.driver");
WebDriver driver = new InternetExplorerDriver();
</pre>