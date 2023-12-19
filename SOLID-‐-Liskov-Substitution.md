Objects of a subclass should be substitutable for objects of the parent class.

For example, we have `Square` derived from `Rectangle`. By their nature, `Rectangle` should have different side lengths for width and height, while `Square` has the same length for all sides and shouldn't have methods to set only width or height. In this case, such inheritance is considered to violate Liskov Substitution principle.

Incorrect:
```python
class Rectangle:
    def __init__(self, height, width):
        self.height = height
        self.width = width

class Square(Rectangle):
    def __init__(self, side_length):
        super().__init__(side_length, side_length)
```

Correct:
```python
class Rectangle:
    def __init__(self, height, width):
        self.height = height
        self.width = width

class Square:
    def __init__(self, side_length):
        self.side_length = side_length
```