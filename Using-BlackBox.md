This is where we provide a step-by-step instruction how to use `BlackBox`, which is a mechanism to include Verilog code in a Chisel project.

The main resource is a working `BlackBox` example provided in the `TryBlackBox` repo, so please go ahead and clone it as follows:

```
git clone https://github.com/apaj/TryBlackBox
```

given that you already have standard Learning Journey environment and toolbox all set up nicely.

In this page we will analyse the working example and another page is coming up that will explain how to make one.

## 1. How it works? Basic Principles

`BlackBox` is created to be a Chisel tool that enables the Verilog part of code to be included in a Chisel project. It can be, therefore, considered as an interface between Chisel and Verilog, but an *interface in the context of code inclusion*, but also an *interface in the context of hardware communication* between Chisel hardware and Verilog hardware. This latter context means that there exist some hardware pins on the Chisel side that we directly connect to the corresponding pins on the Verilog side.

The MWE includes three things:
1. Hardware described in Verilog code,
2. Chisel wrapper code that will be connecting to the hardware in Verilog,
3. Chisel top module that will be instantiated in test harnesses, and 
4. Chisel test harness.

## 2. Where to put Verilog code?

Looking at the repo you just cloned we see the following directory structure:

```
d- src 
d-- main
d--- resources ##################### <<--- this is the root for setResource("/tryblackbox/TryBlackBox.v")
d---- tryblackbox
f----- TryBlackBox.v ############### <<--- this is the Verilog code
d---- scala 
d----- tryblackbox
f------ TryBlackBox.scala ########## <<--- this is the Chisel wrapper code
f------ TryBlackBoxTop.scala ####### <<--- this is the Chisel top module code
d-- test
d--- scala
d---- tryblackbox
f----- TryBlackBoxMain.scala ####### <<--- this is where the top module is instantiated and tested
f----- TryBlackBoxUnitTest.scala ### <<--- this is where the unit tests for the harness are designed
```

To put it clearly: Verilog code is introduced to the Scala file which holds the Chisel wrapper code as follows:

```scala
setResource("/tryblackbox/TryBlackBox.v")
```
whereas the root of `setResource` is in `/src/main/resources/`. Therefore, files holding the Verilog code should be in the location provided by:

```
<project-home>/src/main/resources/tryblackbox/
```

just as `TryBlackBox.v` is in this particular example.

## 3. How to make it work?



## 4. How to run it?



## 5. What do we get?