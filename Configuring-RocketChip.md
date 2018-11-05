(all Scala sources are referenced relatively to `src/main/scala`)
* Default configs are located in `system/Configs.scala` (package `freechips.rocketchip.system`)
* Configs in `system/Configs.scala` are defined as **chained config** - concatenation of partial configs which are defined in `subsystem/Configs.scala`
* `make CONFIG=SomeConfig` within emulator folder will do a lookup for the `freechips.rocketchip.system.SomeConfig` (lookup is done by SBT). That config is NOT required to reside specifically in `system/Configs.scala` file.
* These partial configs are defined as `(View, View, View) => PartialFunction[Any, Any]`
  * Left-hand side arguments are named as `site, here, up` and their meaning are as follows:
    * `site` - **???** _(reference to the whole config chain?)_
    * `here` - used to reference current partial config within configuration chain
    * `up` - used to reference partial configs following current (and thus having lower priority) in configuration chain
  * Right-hand side is a partial function from one of the pre-defined keys (which extends `Field[T]`) to a result of type `T`