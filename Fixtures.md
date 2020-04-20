Fixtures are the functions to run before test function. Also, it helps to feed data to the test function and act as dependencies.

## Basic Fixture function
To make a function as a fixture, you need to mark that function below with the marker
```
@pytest.fixture
```
## Ways to apply fixture to the test function

1. name it in test function parameter
2. usefixtures decorator
3. autouse

Follow the below example,

### 1. name it in test function parameter:

```

```