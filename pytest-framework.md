### Introduction

Pytest is a Python library for testing Python applications. It can be used for all types and levels of software testing

### Conventions for Python test discovery

Files - test\_*.py or *\_test.py files

Functions or Method - test\_ prefixed test functions or methods outside of class

Class - Test\_ prefixed test classes

### Simple example 
Create a .py (sample.py) file with below code

```
def test_01():
     assert 5==6
```
Execute the code by providing below command in terminal
```
pytest sample.py
```


