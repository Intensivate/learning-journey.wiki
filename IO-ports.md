[Previous](Parameters-and-Keys)&nbsp;|&nbsp;[ToC](Adding-an-MMIO-Peripheral)&nbsp;|&nbsp;[Next](MMIO-Chisel-Module)
***
## IO ports

Next, we need the interfaces, the port list, as it is usually referred to in Verilog/VHDL (for some code style comparisons between Verilog and Chisel, check [this out](Comparison-to-Verilog)). For reasons explained a bit down the road, we will need to write the interfaces in a way a bit more complicated than we are used to. In the first run, we do it in two levels of abstraction:
```
class JustReadIO(val w:Int) extends Bundle {
	val outPortToBeRead = Output (Uint(w.W))
}
```
this should actually be familiar from the first pages of the Learning Journey. Our widget has only one port, output oriented, of `unsigned int` type and its width is parameterized by the parameter we defined back at the top, in the `Params` case class. For explanations on ports, bundles, or how unique ports are defined or parameterized, check earlier tutorials.

The second level in ports specification is dictated by the overall structure of chipyard/RocketChip and Chisel projects in general. They use traits (mixins) a lot. So, to follow that terminology we need to wrap the bundle we just created into a trait – its naming has to follow a certain convention: **we get the name by prefixing the name of our project with `Has` and suffixing it with `IO`**. Hence:
```
trait HasJustReadIO extends BaseModule {
	val w: Int
	val io = IO(new JustReadIO(w)) // <== instance of the above bundle
}
```
The first level (bundle) is hardware, i.e. wiring in Chisel land, and the second (trait) is software, i.e. following programming conventions in Diplomacy/Rocket related projects (Scala land).

There’s one more thing related to ports, but we’ll get back to that a bit later.

For now, let's look back at what was done and try visualizing the project so far as shown in **Fig. MMIO.1**.
&nbsp;
![](images/mmio/trait-io.png)

_**Fig. MMIO.1.** Parameters, Key and IO ports (Bundle and trait) written_
***
[Previous](Parameters-and-Keys)&nbsp;|&nbsp;[ToC](Adding-an-MMIO-Peripheral)&nbsp;|&nbsp;[Top](IO-ports)&nbsp;|&nbsp;[Next](MMIO-Chisel-Module)