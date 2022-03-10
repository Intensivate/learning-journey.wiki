# Install `p-chipyard`

To obtain `p-chipyard` do the following:
```
git clone https://bitbucket.org/intensivate/p-chipyard.git
cd p-chipyard
./scripts/init-submodules-no-riscv-tools.sh
./scripts/build-toolchains.sh
```

You can speed up the process if you increase the number of CPUs make may use. That, of course, works only if you actually do have the cores… Anyway, this is how:
```
export MAKEFLAGS=-j2
```
where you can put 4 or whatever correctly describes your system. Either way, those two scripts **will** take time.

In case `git` complains that it can’t access some of the submodules due to certificate expiration [this StackOverflow](https://stackoverflow.com/a/22477284) question provides a number of solutions. In our opinion, the simplest is to just disable certificate checks. Obviously, this is unsafe, however, these are all free/open source projects and we did not recognize any danger to our system integrity. Still, it is important to note that this comes only as a possible solution, without any guarantees – you are the only person responsible for any damage caused if you choose to do so. Here it goes:
```
export GIT_SSL_NO_VERIFY=1
```
**This disables any SSL certificate checks during your work git, for the duration of the current session (terminal) if you just paste it in and press Enter.**

To make sure that your `p-chipyard` environment is fully operational, let’s do two quick tests before any changes/additions to the codebase. To start, go to `p-chipyard` directory and source the `env.sh` script:
```
cd p-chipyard && source env.sh
```
this sets the environment variables, such as `$RISCV`, i.e. points the commands that will follow where to look for specific tools.

Then, the first thing to do is to build the default simulator – basic Rocket-chip:
```
cd sims/verilator
make CONFIG=RocketConfig
```
actually, in this case, the latter part of the second line, the config argument, is optional, since this is the default operation in this `Makefile`, i.e. just running make will be the same in this case.

If this works correctly, you should see something like this in your verilator directory:
```
generated-src
simulator-chipyard-RocketConfig
Makefile
```
whereas the second item is the simulator executive (binary) file. 

The second test is to use this simulator to run a simple program written in C. That is done by first compiling that C code into a RISCV binary, as follows:
```
cd p-chipyard/tests/
make
```
as a result, among other `.riscv` binaries, one called `hello.riscv` will pop up. This is the simplest possible “Hello World” version with `printf` that is translated into RISCV ISA. To run that binary bare metal on the simulator we created in the first step we need to explicitly tell which binary (software) we want to run on which simulator (hardware), as follows:
```
cd p-chipyard/sims/verilator
make CONFIG=RocketConfig BINARY=../../tests/hello.riscv
```
This should end with `Hello World` printed on your terminal. 

In these three steps (setup environment, create simulator, run bare metal binary) we have made sure that everything is correctly set up and we may proceed to developing new hardware. One example would be to [add an MMIO peripheral](Adding-an-MMIO-Peripheral).
