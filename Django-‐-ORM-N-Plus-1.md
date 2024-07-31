ORM n+1 problem is when we use 1 call with ORM to get n records, then n more calls to get related records for each of them. `select_related()` and `prefetch_related()` help avoid this. For example, we have:

```python
class Restaurant(Model):
    place = OneToOneField(Place)
    chef = ForeignKey(Chef)
    waiters = ManyToManyField(Waiter)
```

With one-to-one and many-to-one relation, we use `select_related()` to combine n+1 to a single query through joining tables:

```python
restaurants = Restaurants.objects.select_related("place", "chef")
places = [restaurant.place for restaurant in restaurants]
chefs = [restaurant.chef for restaurant in restaurants]
```

With many-to-many and one-to-many relation, we use `prefect_related()` to combine n queries to a single, additional query:

```python
restaurant = Restaurants.objects.select_related("waiters").find()
waiters = [waiter for waiter in restaurant.waiters]

chef = Chef.objects.select_related("restaurants").find()
restaurants = [restaurant for restaurant in chef.restaurants]
```