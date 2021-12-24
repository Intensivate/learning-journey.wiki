[Previous](MMIO-Chisel-Module)&nbsp;|&nbsp;[ToC](Adding-an-MMIO-Peripheral)&nbsp;|&nbsp;[Top](Memory-Mapping)&nbsp;|&nbsp;[Next](MMIO-TileLink)
***
## Memory Mapping

As this is an MMIO peripheral, we need to let the host (CPU) access a set of peripheral's registers - in this project, there is just one, as we've seen in the `ChiselModule`. In general, the CPU may write to those registers and thus send a command or change settings of the peripheral. By reading, the CPU may obtain information on the peripheral's state or get operation results.

The easiest way to achieve that is using a `trait` (a mixin) that inherits from `HasRegMap`, which brings in Rocket-chip's `regmap` interface. This construct must keep consistency with parameters and bundles. Peripherals of this type usually have to signal the host somehow that they are done with the processing, i.e. that the result of the requested operation is set in the appropriate place in memory. This is where we provide signals for that purpose, say a `ready` signal. Let’s follow the common practice and build another bundle that we, for a reason, call `TopIO`:

```
trait JustReadTopIO extends Bundle {
	val isReady = Output(Bool())
}
```

The `ready` signal is provided to the `TopModule` (`val io: JustReadTopIO`). The `TopModule` extends (i.e. inheriting from) `HasRegMap` and it also gets the parameters (`def params: JustReadParams`). Then we instantiate the `ChiselModule`, i.e. the actual circuit. We can think of this as if the `TopModule` represents a wrapper around the `ChiselModule`.

```
trait JustReadTopModule extends HasRegMap
{
	val io: JustReadTopIO
	implicit val p: Parameters
	def params: JustReadParams

	val isJustRead = Reg(UInt(params.width.W))

	val impl = Module(new JustReadMMIOChiselModule(params.width))

	isJustRead := impl.io.toBeRead

	regmap(
		0x00 -> Seq(
			RegField.r(params.width, isJustRead)) // r is for read-only
	)
}
```

We put the result of the circuit into a register (`isJustRead` in the above code snippet) and then finally we expose that register to the CPU using `regmap` interface. To use `regmap`, we pass it a sequence of pairs. The first element in a pair is an offset from the base address (`params.address`), and in this case it's `0x00` - so no offset. The second element is a sequence of `RegField` objects, where each object maps a different register. `RegField`'s constructor accepts two arguments, register bit width (`params.width`) and the register itself (`isJustRead`). Here we expose only one register of parameterized bit width.


To keep track of what is going on, in this updated graphical representation of our project the wrapper (`TopModule` related) items are shown in red in **Fig. MMIO.3**.

![](images/mmio/hasregmap.png)

_**Fig. MMIO.3**. Memory mapping circuitry (TopModule wrapper of the ChiselModule)  in red_

***
[Previous](MMIO-Chisel-Module)&nbsp;|&nbsp;[ToC](Adding-an-MMIO-Peripheral)&nbsp;|&nbsp;[Top](Memory-Mapping)&nbsp;|&nbsp;[Next](MMIO-TileLink)