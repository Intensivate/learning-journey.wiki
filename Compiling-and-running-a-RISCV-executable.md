This page is about compiling custom C programs and using Sodor to run them.
We recommend that this be done in a VM or container, because the tools for Sodor may collide with the tools for rocket-chip
 
The steps to successfully install `riscv-sodor` are given [here](https://github.com/librecores/riscv-sodor).

After you have installed Sodor (including **all** [these](https://github.com/librecores/riscv-sodor#building-the-processor-emulators) steps) and RV32-compatible compiler (e.g. [this](https://github.com/librecores/riscv-sodor#alternative) or [this](https://gnu-mcu-eclipse.github.io/toolchain/riscv/)), follow steps below to have Sodor simulator run a RISCV binary. A quote about compiler naming from https://gnu-mcu-eclipse.github.io/toolchain/riscv/: 
>don’t be confused by this unfortunate names. The 64 or 32 prefix attached to the architecture does not mean that the toolchain runs on 64-bit or 32-bit platforms only. It does not mean either that the compiler produces 64-bit or 32-bit RISC-V binaries.

Assuming you have path to riscv64-unknown-elf-gcc in your PATH, [env](https://github.com/riscv/riscv-test-env/tree/master) and 
[common](https://github.com/ucb-bar/riscv-benchmarks/tree/master/common) in your `pwd`, this minimal (i.e. each parameter is required) command will compile a RISCV executable for Sodor:

$ riscv64-unknown-elf-gcc -I/_path/to_/env -static -std=gnu99 -O2 -mabi=ilp32 -march=rv32i -o /_path/to_/helloworld.riscv _path/to_/helloworld.c _path/to_/common/syscalls.c _path/to_/common/crt.S -static -nostdlib -nostartfiles -lm -lgcc -T _path/to_/common/test.ld

Note that `env` and `common` can be found in `riscv-tests` and `riscv-tests/benchmarks` respectively (these are submodules of `riscv-sodor`).

After you have sucessfully built `riscv-sodor`, this will make Sodor simulator execute `helloworld.riscv` binary:

    $ path/to/riscv-sodor/emulator/rv32_5stage/emulator +loadmem=/path/to/helloworld.riscv

**N.B. path to +loadmem must be absolute. Simulator fails to find the executable otherwise.**