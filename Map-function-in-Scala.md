The scala map function converts one collection A to another B by applying a function to every element in A .
As per the Scala documentation, the definition of the map method is as follows:
```scala
def map[B](f: (A) ⇒ B): Traversable[B]
```
Important points about map method:
* every collection object has the map() method;
* map() takes some function as a parameter;
* map() applies the function to every element of the source collection;
* map() returns a new collection of the same type as the source collection, each element of which is the result of applying the input function to the corresponding element of the input array.

Simply put, you can call the map function on your collection, pass it a function, or an anonymous function, and transform each element of the collection.

### Basic example
Let's create a two lists, one list of integers and one of strings:
```scala
val nums = List(1, 2, 3)
val fruit = List("apple", "banana", "orange")
```

scala> val numbers = List(1, 2, 3)
numbers: List[Int] = List(1, 2, 3)

scala> numbers.map((i: Int) => i * 2)
res0: List[Int] = List(2, 4, 6)

We see that we made list of three integers (1, 2 and 3) and call map function on that original list numbers. This operation returns another list with the doubled elements.
