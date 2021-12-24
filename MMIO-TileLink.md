[Previous](Memory-Mapping)&nbsp;|&nbsp;[ToC](Adding-an-MMIO-Peripheral)&nbsp;|&nbsp;[Next](MMIO-Cake-Pattern)
***
## Creating TileLink Interface

To complete the periphery, we need a wrapper that makes our widget TileLink ready, hence `TL` in the name of the class. This wrapper is created by extending one of the TileLink standard nodes, called [Register Router](https://chipyard.readthedocs.io/en/latest/TileLink-Diplomacy-Reference/Register-Router.html#). 

It takes the address from our `Params` class and constructs the **bundle** primarily extending `TLRegBundle`, but **with** `JustReadTopIO` as a mixin; it also constructs the **module**, again primarily extending `TLRegModule`, but **with** `JustReadTopModule` as a mixin. 
```
class JustReadTL(params: JustReadParams, beatBytes: Int)(implicit p: Parameters)
	extends TLRegisterRouter(
		params.address, "justread", Seq("apaj,justreadit"),
		beatBytes = beatBytes)(
			new TLRegBundle(params, _) with JustReadTopIO)(
				new TLRegModule(params, _, _) with JustReadTopModule)
```
Now, this project is shown in **Fig. MMIO.4**, below.

![](images/mmio/tilelink.png)

_**Fig. MMIO.4**. TileLink Register Router (TileLink wrapper around our `TopModule`) in purple_

***
[Previous](Memory-Mapping)&nbsp;|&nbsp;[ToC](Adding-an-MMIO-Peripheral)&nbsp;|&nbsp;[Top](MMIO-TileLink)&nbsp;|&nbsp;[Next](MMIO-Cake-Pattern)