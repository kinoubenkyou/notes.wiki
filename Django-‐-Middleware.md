Middlewares are components used to process the request or process the response, before or after views. They are a list configured in `settings.MIDDLEWARE` and can be written as a function or a classe.

As a function, a middleware takes a single callable argument, which is the next middleware or the view, and return it. To process the request or the response, we need a wrapper:

```python
def middleware(callable_):
    def wrapper(request):
        # ...
        response = callable_(request)
        # ...
        return response
    return wrapper
```

As a class, a middleware initializes with a single callable argument, which is also the next middleware or the view. Its instance is callable and we process the request or the response inside the call:

```python
class Middleware:
    def __init__(callable_):
        self.callable_ = callable_

    def __call__(self, request):
        # ...
        response = self.callable_(request)
        # ...
        return response
```