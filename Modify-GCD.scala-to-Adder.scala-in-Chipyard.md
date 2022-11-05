The goal of this wiki doc is to guide you to modify the GCD.scala example found in generators/chipyard/src/main/scala/example. The GCD.scala example is a very nice example as it can create a perhiperal both for TileLink and AXI4 interconnects. Another aspect is that it also includes the blackbox for verilog modules, so if you have a verilog module that you want to connect to rocketchip this is a nice place to start with. The Adder MMIO Peripheral that you will create takes two inputs x and y (exposed as memory-mapped registers) and produces an output adder (another memory-mapped register). You can follow these steps:<br/>

1- Create a new file Adder.scala in example folder. <br/>
2- Copy the code from GCD.scala into the new file. <br/>
3- Replace GCD everywhere with Adder, for example, GCDParams with AdderParams, GCDKey with AdderKey, GCDIO with AdderIO and so on. An easy approach would be to replace "GCD" with "Adder" in the code. Note "GCD" shall be considered case sensitive and "gcd" shall be replaced with "adder" to make differentiation easier. <br/>
4- Now we need to make logic changes, first is change the class AdderIO to the following <br/>
`class AdderIO(val w: Int) extends Bundle {`<br/>
  `val x = Input(UInt(w.W))`<br/>
  `val y = Input(UInt(w.W))`<br/>
  `val adder = Output(UInt(w.W))`<br/>
`}`<br/>
5- Next is modify the AdderMMIOChiselModule as following: <br/>
`// DOC include start: Adder chisel`<br/>
`class AdderMMIOChiselModule(val w: Int) extends Module`<br/>
  `with HasAdderIO`<br/>
`{`<br/>
  `val adder   = RegInit(0.U(w.W))`<br/>
  `io.adder := adder`<br/>
  `adder := io.x + io.y`<br/>
`}`<br/>
`// DOC include end: Adder chisel`<br/>
6- Next is to modify the AdderModule as following:<br/> 
`// DOC include start: Adder instance regmap`<br/>
`trait AdderModule extends HasRegMap {`<br/>
  `val io: AdderTopIO`<br/>
  `implicit val p: Parameters`<br/>
  `def params: AdderParams`<br/>
  `val x = Reg(UInt(params.width.W))`<br/>
  `val y = Reg(UInt(params.width.W)) `<br/>
  `val adder = Reg(UInt(params.width.W))`<br/>
  `val impl = if (params.useBlackBox) {`<br/>
    `Module(new AdderMMIOBlackBox(params.width))`<br/>
  `} else {`<br/>
    `Module(new AdderMMIOChiselModule(params.width))`<br/>
  `}`<br/>
  `impl.io.x := x`<br/>
  `impl.io.y := y`<br/>
  `adder := impl.io.adder`<br/>
`  regmap(`<br/>
    `0x00 -> Seq(`<br/>
      `RegField.w(params.width, x)), `<br/>
    `0x04 -> Seq(`<br/>
      `RegField.w(params.width, y)), `<br/>
    `0x08 -> Seq(`<br/>
      `RegField.r(params.width, adder))) `<br/>
`}`<br/>
`// DOC include end: Adder instance regmap`<br/>
7- Changes in Chisel are complete, you can go now to tests/gcd.c file, create a new c file called Adder.c, copy the code from gcd.c here and modify. Note: Since, there are three registers exposed from Adder MMIO peripheral, we need to change the #define for x, y, and adder (which is the output from Adder MMIO perhipheral), Similarly, you need to change the adder_ref, complete code is the following:

`#include<stdio.h>`<br/>
`#include "mmio.h"`<br/>
`#define ADDER_X 0x2000`<br/>
`#define ADDER_Y 0x2004`<br/>
`#define ADDER_ADDER 0x2008`<br/>
`unsigned int adder_ref(unsigned int x, unsigned int y) {`<br/>
  `return (x + y);`<br/>
`}`<br/>
`// DOC include start: ADDER test`<br/>
`int main(void)`<br/>
`{`<br/>
  `printf("Enter ADDER computation:\n\r");`<br/>
  `uint32_t result, ref, x = 20, y = 15;`<br/>
  `reg_write32(ADDER_X, x);`<br/>
  `reg_write32(ADDER_Y, y);`<br/>
  `result = reg_read32(ADDER_ADDER);`<br/>
  `ref = adder_ref(x, y);`<br/>
  `if (result != ref) {`<br/>
    `printf("Hardware result %d does not match reference value %d\n", result, ref);`<br/>
    `return 1;`<br/>
  `}`<br/>
  `printf("ADDITION of 20 and 15 is %d\n\r",result);`<br/>
  `return 0;`<br/>
`}`<br/>
`// DOC include end: ADDER test`<br/>
