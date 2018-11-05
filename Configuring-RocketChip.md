* `make CONFIG=SomeConfig` within emulator folder will do a lookup for the `freechips.rocketchip.system.SomeConfig` (lookup is done by SBT)
* Configs are located in `src\main\scala\system\Configs.scala` (package `freechips.rocketchip.system`)
* Configs in `system\Configs.scala` are defined as concatenation of partial configs, which are defined in `subsystem\Configs.scala`