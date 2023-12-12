Objects of a subclass should be substitutable for objects of the parent class.

For example, we have `Square` class derived from `Rectangle` class. By their nature, `Rectangle` should have different side lengths for width and height, while `Square` should have the same length for all sides and shouldn't have methods to set only width or height. In this case, such inheritance is considered to violate Liskov Substitution principle.

However, for cases where the shapes are immutable, it would make sense for `Square` to be derived from `Rectangle` and the principle is not considered to be violated.