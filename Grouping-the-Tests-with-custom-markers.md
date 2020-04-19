Grouping of similar/multiple test case can be done in pytest. Pytest allows us to use custom markers on test functions. To mark the test functions you can use the below decorator on the test functions

```
@pytest.mark.<markername>
```

And you can execute the marked test function with following option,

```
pytest -m <markername>
```

## Q&A

### What is PytestUnknownMarkWarning?
Custom Markers should be registered before executing it. PytestUnknownMarkWarning will emmited on use of unknown markers.
For info. refer,
![https://docs.pytest.org/en/latest/warnings.html](https://docs.pytest.org/en/latest/warnings.html)