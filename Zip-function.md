# Zip function

## Introduction

Zip method is used with collections. When we have two collections of the same or different data types we can create a new collection consisting of pairs/tuples of elements from both collections. Something like this:

```
CollectionN = 1, 2, 3
CollectionA = a, b, c
CollectionZ = CollectionN.zip(CollectionA)
// where CollectionZ equals: (1, a), (2, b), (3, c)
```

In pure Scala these collection can be of different data types like above. However, the main application of the `zip` function in Chisel is for the purpose of connecting up bundles of signals. Since it is not possible to connect two signals of different Chisel data types, we don't use `zip` on collections of different types in Chisel.

## Example from Rocket-chip

Let's take a look at a practical example from [Rocket-chip](https://github.com/chipsalliance/rocket-chip) project. [Here's an interesting line of code](https://github.com/chipsalliance/rocket-chip/blob/74d65ca320cf5f296b39dc5218f6f099e08e2794/src/main/scala/tile/Interrupts.scala#L82):

```
(async_ips ++ periph_ips ++ seip ++ core_ips).zip(interrupts).foreach { case(c, i) => c := i }
```

Let's understand each piece separately. This part:

```
async_ips ++ periph_ips ++ seip ++ core_ips
```

is concatenating collections into one single new collections having all elements of 4 collections in series.

Next:

```
(async_ips ++ periph_ips ++ seip ++ core_ips).zip(interrupts)
```

the `zip` function is called upon that new collection with an argument (`interrupts`) which is also a collection. The `zip` function pairs up members of these two collections to create a new collection consisting of pairs of elements of two collections, like demonstrated in the introduction above.

Finally:

```
(async_ips ++ periph_ips ++ seip ++ core_ips).zip(interrupts).foreach { case(c, i) => c := i }
```

here, `foreach` is used to connect two elements of a pairs, for every element (i.e. for every pair within the new, "zipped" collection) with each other as Chisel connections.

Looking at the part

```
case(c, i) => c := i
```

more carefully, here's the meaning of each piece:
1. `=>` operator is a pure Scala operator used to [define functions](https://docs.scala-lang.org/tour/basics.html#functions), i.e. everything on the left hand side is a list of parameters and on the right hand side is an expression involving the parameters telling, what the function will do with the parameters coming in from the left. In Scala, functions don't have to have names, they may be anonymous. 
1. `case` is a keyword used for matching patterns in Scala; in this particular case (no pun intended), it is used to match the pattern of `(c, i)`, i.e. make sure that the parameter on the left hand side is a tuple
1. `:=` is a Chisel operator for making hardware connections, so what this function does on the right hand side is that it establishes a hardware collection (`assign` in Verilog) between the nodes coming in as parameters in a tuple.
1. thanks to `foreach` above, this interconnection is executed for every pair of members of the newly created sequence.

## Demonstration in Verilog

Since Rocket-chip is quite a large project, let's look at a generated Verilog of an equivalent example, just much simpler. First of all, here's the Chisel RTL of trivial `Passthrough` module:

```
class Passthrough extends Module {
  val io = IO(new Bundle {
    val in_1 = Input(UInt(4.W))
    val in_2 = Input(UInt(4.W))
    val in_3 = Input(UInt(4.W))
    val in_4 = Input(UInt(4.W))
    val in_5 = Input(UInt(4.W))
    val in_6 = Input(UInt(4.W))
    val out_1 = Output(UInt(4.W))
    val out_2 = Output(UInt(4.W))
    val out_3 = Output(UInt(4.W))
    val out_4 = Output(UInt(4.W))
    val out_5 = Output(UInt(4.W))
    val out_6 = Output(UInt(4.W))
  })
    
  val my_seq_1 = Seq(io.in_1, io.in_2, io.in_3)
  val my_seq_2 = Seq(io.in_4, io.in_5, io.in_6)
  val my_seq_3 = Seq(io.out_1, io.out_2, io.out_3, io.out_4, io.out_5, io.out_6)
  val new_seq = (my_seq_1 ++ my_seq_2).zip(my_seq_3)
  println(new_seq)
  new_seq.foreach{ case(c, i) => i := c }
}
```

Note how we have all the steps explained in the Rocket-chip example above: concatennation, zipping and connecting up (using `foreach`, `=>` and `:=`). 

Ok, let's see what happens behind the curtains. After the elaboration phase, this is the generated Verilog:

```
module Passthrough(
  input        clock,
  input        reset,
  input  [3:0] io_in_1,
  input  [3:0] io_in_2,
  input  [3:0] io_in_3,
  input  [3:0] io_in_4,
  input  [3:0] io_in_5,
  input  [3:0] io_in_6,
  output [3:0] io_out_1,
  output [3:0] io_out_2,
  output [3:0] io_out_3,
  output [3:0] io_out_4,
  output [3:0] io_out_5,
  output [3:0] io_out_6
);
  assign io_out_1 = io_in_1; // @[cmd25.sc 23:37]
  assign io_out_2 = io_in_2; // @[cmd25.sc 23:37]
  assign io_out_3 = io_in_3; // @[cmd25.sc 23:37]
  assign io_out_4 = io_in_4; // @[cmd25.sc 23:37]
  assign io_out_5 = io_in_5; // @[cmd25.sc 23:37]
  assign io_out_6 = io_in_6; // @[cmd25.sc 23:37]
endmodule
```

Note how in the end inputs are passed on (assigned) to appropriate outputs of the module.