Entities must depend on abstractions, not on concretions.

For example, we have `cook()` that calls `fry()` in `Pan`. If we add `Pot` with `boil()`, we have to modify it `cook()` to call `boil()`. This violates the principle. Instead we should have `Tool` as an abstraction, and `cook()` should call `prepare()` in it.

Incorrect:
```python
class Pan:
    def fry(self):
        # ...

class Pot:
    def boil(self):
        # ...

def cook(tool):
    if isinstance(tool, Pan):
        self.tool.fry()
    elif isinstance(tool, Pot):
        self.tool.boil()
```

Correct:
```python
class Tool(ABC):
    @abstractmethod
    def prepare(self):
        raise NotImplemented

class Pan(Tool):
    def prepare(self):
        # ...

class Pot(Tool):
    def prepare(self):
        # ...

def cook(tool):
    self.tool.prepare()
```