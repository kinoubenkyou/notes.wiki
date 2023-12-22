ORM n+1 problem is when we use 1 call with ORM to get n records, then n more calls to get related records for each of them. `select_related()` and `prefetch_related()` help avoid this. For example, we have:

```python
class Classs(Model):
    # ...

class Classsroom(Model):
    classs = OneToOneField(Classs, related_name="classs_room")

class Student(Model):
    classs = ForeignKey(Classs, related_name="students")

class Teacher(Model):
    classs = ManyToManyField(Classs, related_name="teachers")
```

With one-to-one relation, we use `select_related()` to combine n+1 to a single query through joining tables:

```python
class_rooms = ClassRoom.objects.filter().select_related("classs")
classses = [class_room.classs for class_room in class_rooms]

classses = Classs.objects.filter().select_related("class_room")
class_rooms = [classs.class_room for classs in classses]
```

Similar with many-to-one direction:

```python
students = Student.objects.filter().select_related("classs")
classses = [student.classs for student in students]
```

With many-to-many relation, we use `prefect_related()` to combine n queries to a single, additional query:

```python
teachers = Teacher.objects.filter().prefetch_related("classses")
classses = [teacher.classes for teacher in teachers]

classses = Classs.objects.filter().prefetch_related("teachers")
teachers = [classs.teachers for classs in classses]
```

Similar with one-to-many direction:

```python
classses = Classs.objects.filter().prefetch_related("students")
students = [classs.students for classs in classses]
```