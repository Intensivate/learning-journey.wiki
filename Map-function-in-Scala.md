The scala `map` function converts one collection A to another B by applying a function to every element in A .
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

### Basic examples
Let's create a two lists, one list of integers and one of strings:
```scala
val nums = List(1, 2, 3)
```
If we call map function like this:
```scala
val result = nums.map((i: Int) => i * 2)
println(s"Resulting list of numbers = $result")
```
Output would be: `Resulting list of numbers = List(2, 4, 6)`

We see that this operation returns another list with the doubled elements.

Let's create another list, this time list of strings
```scala
val str = List("one", "two", "three")
```
We can call scala built in functions, something like this:
```scala
println(s"Original list: $str")
val caps = str.map(_.capitalize)
println(s"Capital first letter: $caps")
val lengths = str.map(_.length)
println(s"Lengths of strings: $lengths")
```
Output of this code is: 
```
Original list: List(one, two, three)
Capital first letter: List(One, Two, Three)
Lengths of strings: List(3, 3, 5)
```
We need to distinguish between map() and Map(which is a collection of key/value pairs).
