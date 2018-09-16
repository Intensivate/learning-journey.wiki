Till now I believe this sentence in the tutorials describes my experience > "The elegance of Chisel code will surely surprise you!"

Confusing parts:

1- In the vec class 
`val reg_vec32 = Reg(Vec(Seq.fill(32){ UInt() }))
`
I think that seq.fill(32) defines that it will be 32 registers but I can't know what the width of the register. should we add UInt(32.W) to define a width of 32bit?, If we don't it will be 1bit register, is that right?


2- Every time I try to maka a new .scala file like MyMux.scala in learning journey problems file and MyMuxTests.scala in learning journey tests file and then try to run it using
`test:run-main problems.Launcher MyMux`

I got an error says `Bad tutorial name: MyMux
`