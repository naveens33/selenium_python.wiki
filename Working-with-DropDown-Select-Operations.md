Select is a class which is provided by Selenium to perform multiple operations on DropDown object. This class can be found under the Selenium’s selenium.webdriver.support.ui module.

`from selenium.webdriver.support.ui import Select `

Declare the drop-down element as an instance of the Select class

`fromaccele=driver.find_element_by_xpath("//*[@id='tf_fromAccountId']")`

`fromaccselect=Select(fromaccele)`

Can control the dropdown by using any of the available Select methods

