Clients shouldn’t be forced to depend on methods they do not use.

For example, we have `Eagle` derived from `Animal` with `fly()`. In the future, if we add `Duck` and derive it from from `Animal`, we have to add `swim()` to `Animal` and implement it for `Eagle` too. This violates the principle. Instead we should have `Flyable` and `Swimable` separately, with `Eagle` derived from the first and `Duck` from both.

Incorrect:
```python
class Animal(ABC):
    @abstractmethod
    def fly(self):
        raise NotImplementedError

    @abstractmethod
    def swim(self):
        raise NotImplementedError

class Eagle(Animal):
    def fly(self):
        # ...

    def swim(self):
        # ...

class Duck(Animal):
    def fly(self):
        # ...

    def swim(self):
        # ...
```

Correct:
```python
class Flyable(ABC):
    @abstractmethod
    def fly(self):
        raise NotImplementedError

class Swimable(ABC):
    @abstractmethod
    def swim(self):
        raise NotImplementedError

class Eagle(Flyable):
    def fly(self):
        # ...

class Duck(Flyable, Swimable):
    def fly(self):
        # ...

    def swim(self):
        # ...
```