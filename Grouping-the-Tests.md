Grouping of similar/multiple test case can be done in pytest. Pytest allows us to use markers on test functions. To mark the test functions you can use the below decorator on the test functions

```
@pytest.mark.smoke
```

And you can execute the marked test function with following option,

```
pytest -m smoke 
```