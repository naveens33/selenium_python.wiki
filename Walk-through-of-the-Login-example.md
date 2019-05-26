Lets walk through the login example 

> Refer the .py files in [login_scenario.py](https://github.com/naveens33/selenium_python/blob/master/examples/login_scenario.py)

Initially, all the basic modules required are imported. The selenium.webdriver module provides all the WebDriver implementations.

`from selenium import webdriver`

`driver =webdriver.Chrome(r'..\chromedriver.exe')`

`driver.maximize_window()`

The driver.get() method will navigate to a page given by the URL. WebDriver will wait until the page has fully loaded  before returning control to the script. It’s worth noting that if the page uses a lot of AJAX on load then WebDriver may not know when it has completely loaded.

`driver.get("http://zero.webappsecurity.com/")`

WebDriver offers a number of ways to find elements using one of the find_element_by_* methods. For example, the button  element can be located by its id attribute using find_element_by_id method. Detailed explanation of finding elements is available in the [Locator Strategy page](nolink.n). find_element_by_* method find the element in the page and return the web element. 

`signin=driver.find_element_by_id("signin_button")`

`signin.click()`

`driver.find_element_by_id("user_login").send_keys("username")`

`driver.find_element_by_id("user_password").send_keys("password")`

`driver.find_element_by_name("submit").click()`

`assert "Zero - Account Summary"==driver.title`

`driver.quit()`