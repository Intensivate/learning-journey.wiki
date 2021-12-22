[Previous](MMIO-Chisel-Module)&nbsp;|&nbsp;[ToC](Adding-an-MMIO-Peripheral)&nbsp;|&nbsp;[Top](Memory-Mapping)&nbsp;|&nbsp;[Next](MMIO-TileLink)
***
## Memory Mapping

As this is an MMIO peripheral, we need to map its registers to the host main memory. This is done with a `trait` (a mixin) that inherits from `HasRegMap`. This construct must keep consistency with parameters and bundles. Peripherals of this type usually have to signal the host somehow that they are done with the processing, i.e. that the result of the requested operation is set in the appropriate place in memory. This is where we provide signals for that purpose, say a `ready` signal. Let’s follow the common practice and build another bundle that we, for a reason, call `TopIO`:

```
trait JustReadTopIO extends Bundle {
	val isReady = Output(Bool())
}
```

The `ready` signal is provided to the `TopModule` extending (i.e. inheriting from) `HasRegMap`, plus the parameters, and then we instantiate the `ChiselModule`, i.e. the actual circuit. We can think of this as if the `TopModule` represents a wrapper around the `ChiselModule`.

We put the result of the circuit into a register (`isJustRead` in the below code snippet) and then finally we map that register to the memory location (stored in `params.address`) using `regmap` construct. The register is mapped to a location defined in the `Params` class plus the offset (in this case `0x00`, so no offset) given within the `regmap`:
```
trait JustReadModule extends HasRegMap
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

To keep track of what is going on, in this updated graphical representation of our project the wrapper (`TopModule` related) items are shown in red in **Fig. MMIO.3**.

![](images/mmio/hasregmap.png)

_**Fig. MMIO.3**. Memory mapping circuitry (TopModule wrapper of the ChiselModule)  in red_

***
[Previous](MMIO-Chisel-Module)&nbsp;|&nbsp;[ToC](Adding-an-MMIO-Peripheral)&nbsp;|&nbsp;[Top](Memory-Mapping)&nbsp;|&nbsp;[Next](MMIO-TileLink)