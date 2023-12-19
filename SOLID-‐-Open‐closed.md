Software entities should be open for extension but closed for modification.

For example, we have `Rectangle` derived from `Shape` and `get_area()` in `Shape`. If we implement another shape, it would require modification on `Shape`'s `get_area()`. This violates the principle. Instead we should have `get_area()` in `Rectangle` and when we implement other shapes' class, they should have their own version of `get_area()`.

Incorrect:
```python
class Shape:
    # ...

    def get_area(self):
        if isinstance(self, Rectangle):
            return self.height * self.width
        elif isinstance(self, Circle):
            return math.pi * self.radius ** 2

class Circle(Shape):
    # ...

class Rectangle(Shape):
    # ...
```

Correct:
```python
class Shape:
    # ...

class Circle(Shape):
    # ...

    def get_area(self):
        return math.pi * self.radius ** 2

class Rectangle(Shape):
    # ...

    def get_area(self):
        return self.height * self.width
```
