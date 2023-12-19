A class should have only one reason to change.

For example, we have `Rectangle` and `output()` in it to print out the area. If in the future, the format for `output()` changes, `Rectangle` would change because of a reason not related to being rectangle. This violates the principle. Instead we should have `Outputter` dedicated to the responsibility to output `area` of anything that has such property.

Incorrect:
```python
class Rectangle:
    # ...

    def output(self):
        print(self.area)

Rectangle().output()
```

Correct:
```python
class Outputter:
    # ...

    @staticmethod
    def output(object_):
        print(object_.area)

Outputter.output(Rectangle())
```