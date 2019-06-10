Most of the web applications are developed using Ajax and Javascript. When a page is loaded by the browser the elements which we want to interact with may load at different time intervals. Not only it makes this difficult to identify the element but also if the element is not located it will throw an "ElementNotVisibleException" exception. Using Waits, we can resolve this problem.

### Selenium Web Driver Waits

* Implicit Wait
* Explicit Wait

## Implicit Wait
An implicit wait when used is set to the WebDriver instance and is applied to all the web elements. In implicit wait the webdriver polls the DOM to check the availability of the webElement and waits till the maximum time specified before throwing NoSuchElementException.

`driver.implicitly_wait(10) # seconds`

## Explicit Wait

Unlike implicit waits, the explicit waits are applied to each and every webElement. In explicit wait, certain conditions are defined for which the webDriver instance waits before locating webElements or performing actions on them. Some of the most common conditions specified in explicit waits are- 
elementToBeClickable, presenceOfElementLocated etc.

`from selenium import webdriver`

`from selenium.webdriver.common.by import By`

`from selenium.webdriver.support.ui import WebDriverWait`

`from selenium.webdriver.support import expected_conditions as EC`

`driver = webdriver.Chrome()`

`try:`

    `driver.maximize_window()`

    `driver.get("http://zero.webappsecurity.com/index.html")`

    `wait=WebDriverWait(driver,10)`

    `signin =wait.until(EC.visibility_of_element_located((By.ID,"signin_button")))`

    `signin.click()`

`except Exception as err:`

    `print("Error: "+str(err))`

`finally:`

    `driver.close()`
