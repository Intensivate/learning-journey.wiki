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
val fruit = List("apple", "banana", "orange")
```
We can call scala built in functions, something like this:
```scala
println(s"Original list: $fruit")
val caps = fruit.map(_.capitalize)
println(s"Capital first letter: $caps")
val lengths = fruit.map(_.length)
println(s"Lengths of strings: $lengths")
```
Output of this code is: 
```
Original list: List(apple, banana, orange)
Capital first letter: List(Apple, Banana, Orange)
Lengths of strings: List(5, 6, 6)
```
### Example of using map and zip functions

We will use two lists from last example:
```scala
val map = (nums zip fruit).toMap
println(s"$map")
```
Output will be: `Map(1 -> apple, 2 -> banana, 3 -> orange)`.

The (nums [zip](https://github.com/Intensivate/learning-journey/wiki/Zip-function-in-Scala) fruit) will actually produce a list of tuples, in our case it will be ((1, "apple"),(2, "banana"),(3, "orange")) and then, the toMap function will convert the list of tuples into Map by using the first value in the tuple as key and second value as value.
