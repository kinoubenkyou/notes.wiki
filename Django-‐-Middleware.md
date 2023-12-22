```python
def middleware(callable):
    def wrapper(request):
        # ...
        response = callable(request)
        # ...
        return response
    return wrapper

pipeline = middleware1(
    middleware2(
        view
    )
)

pipeline(request)
```