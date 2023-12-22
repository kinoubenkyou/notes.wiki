```python
def middleware1(callable):
    def wrapper(request):
        # ...
        response = callable(request)
        # ...
        return response
    return wrapper
```