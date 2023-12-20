The syntax:
```python
@decorator
def function():
    # ...
```

is the same as:
```python
def function():
    # ...

function = decorator(function)
```

Decorators take the decorated function as their first argument and should return it:
```python
def decorator(function_):
    # ...
    return function_

@decorator
def function():
    # ...
```

To access the decorated function's parameters, we need a wrapper:
```python
def decorator(function_):
    def wrapper(*args, **kwargs)
        # ...
        return function_(*args, **kwargs)
    return wrapper

@decorator
def function(*args, **kwargs):
    # ...
```