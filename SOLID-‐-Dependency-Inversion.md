Entities must depend on abstractions, not on concretions.

For example, we have `Chef` that calls method from `Pan`. If we

Incorrect:
```python
class Pan:
    def fry(self):
        # ...

class Pot:
    def boil(self):
        # ...

class Chef:
    def __init__(self, tool):
        self.tool = tool

    def cook(self):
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

class Chef:
    def __init__(self, tool):
        self.tool = tool

    def cook(self):
        self.tool.prepare()
```