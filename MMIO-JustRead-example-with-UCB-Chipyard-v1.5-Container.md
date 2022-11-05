While following the MMIO JustRead example with a docker container from UCB containing Chipyard v1.5, some of the issue that came up and their solution is given below. 

1- Make in chipyard/sims/verilator to generate a simulator resulted in error related to FIRRTL tool version which was fixed using [https://github.com/ucb-bar/chipyard/commit/58f36423b14d6729fdca402784fb9a73062555d2](https://github.com/ucb-bar/chipyard/commit/58f36423b14d6729fdca402784fb9a73062555d2)

2- Running the software bare-metal code resulted in error solved with [https://github.com/ucb-bar/chipyard/issues/232](https://github.com/ucb-bar/chipyard/issues/232)
and error solved with [https://github.com/ucb-bar/chipyard/issues/776](https://github.com/ucb-bar/chipyard/issues/776)

3- The next error was related to chipyard.iobinder.*, to solve this error do the following modifications to the learning journey code i.e the chipyard.iobinder needs to be removed and chipyard.config.AbstractConfig needs to be added. Check this [https://github.com/ucb-bar/chipyard/blob/03083507d3c47ffb943bb4162f7b992082f84363/generators/chipyard/src/main/scala/config/AbstractConfig.scala#L44-L61](https://github.com/ucb-bar/chipyard/blob/03083507d3c47ffb943bb4162f7b992082f84363/generators/chipyard/src/main/scala/config/AbstractConfig.scala#L44-L61) for more details 

`// DOC include start: JustRead`<br/>
`class JustReadTLRocketConfig extends Config(`<br/>
`new chipyard.example.WithJustRead ++ // Use our MMIO peripheral, connect TL`<br/>
`new freechips.rocketchip.subsystem.WithNBigCores(1) ++`<br/>
`new chipyard.config.AbstractConfig)`<br/>
`// DOC include end: JustRead`<br/>
