A class should have only one reason to change.

For example, we have `Rectangle` class and need to output its area. We can simply add a method to calculate and print out area. In this case, the class is considered to violate Single Responsibility principle by having two functionalities. To comply with the principle, we can create `Outputter` class to handle printing out while `Rectangle` can keep the calculating.

The key here is to foresee potential requirements in the future. If we need another shape, such as `Circle` class, the first design would make the classes having duplicated codes for printing out the area.