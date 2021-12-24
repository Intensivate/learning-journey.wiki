[Previous](Mix-in-the-MMIO-Peripheral)&nbsp;|&nbsp;[ToC](Adding-an-MMIO-Peripheral)&nbsp;|&nbsp;[Top](MMIO-Verification)&nbsp;|&nbsp;[Next](MMIO-Final-Remarks)
***
## Verification

Go to our old directory sims/verilator and build the Rocket-chip simulator that includes our MMIO peripheral, as follows:
```
cd p-chipyard/sims/verilator
make CONFIG=JustReadTLRocketConfig
```
this should result in another binary called:
```
simulator-chipyard-JustReadTLRocketConfig
```
If that works, it means all the Chisel and Scala are well written, and it’s time to check if all the RTL is connected and mapped properly. 

We use a small test program found in tests directory, `justread.c` shown here:
```
#include <stdio.h>
#include "mmio.h"

#define TOBEREAD 0x2000

unsigned int justRead_ref() {
  return 230;
}

int main(void)
{
  uint32_t result, ref;

  // wait for peripheral to complete
  //while ((reg_read32(TOBEREAD) & 230) == 0) ;

  result = reg_read32(TOBEREAD);
  ref = justRead_ref();

  if (result != ref) {
    printf("Hardware result %d does not match reference value %d\n", result, ref);
    return 1;
  }
  printf("Correct, because result = %d and reference value also = %d\n\n", result, ref);
  return 0;
}
```

The stuff it does related to our widget are:
* includes the `mmio.h` header file <== required for access to specific addresses,
* defines the address block where the widgets registers are mapped (has to be aligned with the peripheral's parameter address),
* reads a register by calling the `reg_read32` function that takes the above defined address as argument and returns the value stored in that location.

When we run `make` inside the `p-chipyard/tests` directory back during the `p-chipyard` [installation check phase](Install-p-chipyard), the RISCV binary of this small C program was also built. Now, just pass that binary to the simulator containing the `JustRead` MMIO peripheral:
```
make CONFIG=JustReadTLRocketConfig BINARY=../../tests/justread.riscv
```
After a while, the output should look like this:
```
[UART] UART0 is here (stdin/stdout).
Correct, because result = 230 and reference value also = 230
```
If it's not, [let us know](mailto@aleksandar.pajkanovic@gmail.com).
***
[Previous](Mix-in-the-MMIO-Peripheral)&nbsp;|&nbsp;[ToC](Adding-an-MMIO-Peripheral)&nbsp;|&nbsp;[Top](MMIO-Verification)&nbsp;|&nbsp;[Next](MMIO-Final-Remarks)