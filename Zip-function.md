# Zip function

Zip method is used with collections. When we have two collections of the same or different data types we can create a new collection consisting of pairs/tuples of elements from both collections. Something like this:

```
CollectionN = 1, 2, 3
CollectionA = a, b, c
CollectionZ = CollectionN.zip(CollectionA)
// where CollectionZ equals: (1, a), (2, b), (3, c)
```

In pure Scala these collection can be of different data types like above. However, the main application of the `zip` function in Chisel is for the purpose of connecting up bundles of signals. Since it is not possible to connect two signals of different Chisel data types, we don't use `zip` on collections of different types in Chisel.

Let's take a look at a practical example from [Rocket-chip](https://github.com/chipsalliance/rocket-chip) project
(async_ips ++ periph_ips ++ seip ++ core_ips)

Above line is the concatenation of 4 collections into one (not pairs or something), one single new collections having all elements of 4 collections.
(async_ips ++ periph_ips ++ seip ++ core_ips).zip(interrupts)
Then zip function is called upon that new collection with an argument (interrupts), and that is also a collection. Zip function concatenates these two collections to create a new collection consisting of pairs of elements of two collections.
(async_ips ++ periph_ips ++ seip ++ core_ips).zip(interrupts).foreach { case(c, i) => c := i }
And foreach is used to connect two elements of all pairs with each other as chisel connections. (edited) 