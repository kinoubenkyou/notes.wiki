Software entities should be open for extension but closed for modification.

For example, we have `Rectangle` derived from `Shape` and `get_area()` in `Shape`. If we add another shape, we have to modify `Shape`'s `get_area()`. This violates the principle. Instead we should have `get_area()` in `Rectangle` and when we add other shapes' class, they should have their own version of `get_area()`.

Incorrect:
```python
class Shape:
    def get_area(self):
        if isinstance(self, Rectangle):
            return self.height * self.width
        elif isinstance(self, Circle):
            return pi * self.radius ** 2

class Rectangle(Shape):
    # ...

class Circle(Shape):
    # ...
```

Correct:
```python
class Shape:
    # ...

class Rectangle(Shape):
    def get_area(self):
        return self.height * self.width

class Circle(Shape):
    def get_area(self):
        return pi * self.radius ** 2
```
