# Adding an MMIO Peripheral

## Prerequisites

To make sense from this tutorial, familiarity with the following is required:
1. basic understanding of the Chisel language - we advise you take the [Learning Journey](https://github.com/Intensivate/learning-journey), that will bring you up to speed very quickly
1. working installation of [chipyard](https://github.com/ucb-bar/chipyard). While this should work with newer versions of `chipyard`, possibly with adaptations in the outer (in relation to the widget) configurations, we recommend you stick with the version of `chipyard` we’ve branched off a while back – it may be found at Intensivate’s public repository under the name [p-chipyard](https://bitbucket.org/intensivate/p-chipyard.git) - we provide detailed instructions on how to get it going [here](Install-p-chipyard).
1. while waiting for `p-chipyard` to set up (it will take a while), read the [Introduction to Cake Pattern](Cake-Pattern-Figs-ToC)

Once `p-chipyard` is confirmed to be running successfully by all three tests (explained in the prerequisite number 2), come back to this tutorial. We start by proposing a project task and then we take small steps towards providing a solution, one per each section listed below.

## Table of Contents:

* [Project Task](MMIO-Project-Task)
* [[Parameters and Keys]]
* [[IO ports]] - a `Bundle` and a `trait`
* [Chisel Module (the actual circuit)](MMIO-Chisel-Module)
* [[Memory Mapping]]
* [Enabling TileLink](MMIO-TileLink)
* [Cake Pattern](MMIO-Cake-Pattern)
* [[Including the Peripheral into the SoC]] <== TBD
* [Verification](MMIO-Verification) <== TBD (show de-assembled code and discuss)
* [Final Remarks](MMIO-Final-Remarks) <== TBD (show what's wrapped into what, the onion diagram and ask that input port is added and an incrementor circuit is made)

***
[Next](MMIO-Project-Task)