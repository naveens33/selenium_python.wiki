If you have installed Selenium Python in PyCharm , you can start scripting like this 

`from selenium import webdriver`

`driver=webdriver.Chrome(executable_path=r'..\chromedriver.exe')`

`driver.maximize_window()`

`driver.get("http://zero.webappsecurity.com/")`

`driver.quit()`

> Refer the .py files in [different_browser](https://github.com/naveens33/selenium_python/tree/master/different_browser) folder for basic understanding 

## Thing to discuss on this session:

### How do I launch the browser using WebDriver?

The following syntax can be used to launch Browser:

`driver=webdriver.Chrome(executable_path='URL')`

`driver=webdriver.Firefox(executable_path='URL')`

`driver=webdriver.Ie(executable_path='URL')`

### Difference b/w driver.close() and driver.quit()

* driver.close()

The driver.close() command is used to close the current browser window having focus. In case there is only one browser open then calling driver.close() quits the whole browser session. And driver.close() will not terminate the chromedriver.exe in the background

* driver.quit() 

The driver.quit() is used to quit the whole browser session along with all the associated browser windows, tabs and pop-ups. And driver.quit() will terminate the chromedriver.exe 

