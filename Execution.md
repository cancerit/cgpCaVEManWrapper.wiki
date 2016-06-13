# How to Run cgpCaVEManWrapper

1. [Single Host Execution](#-single-host-execution)
2. [Farm style execution](#-farm-style-execution)

Option [2](#-farm-style-execution) provides more control over individual steps in the process. For CaVEMan option [2](#-farm-style-execution) is preferred as option [1](#-single-host-execution) results in much longer runtimes.

## Single host execution

Single host execution does require a reasonable level of resources. Minimum specification (Based on WGS at 30x coverage):

* CPU 32
* RAM (Gb) 4 / CPU (Some data may require far higher resources)

**NB The code will recover from failure and restart at the last successful section.**

## Farm style execution

For users with access to a compute farm it is possible to break down the execution into the component parts (see [Overview](#-overview-of-cgpcavemanwrapper-workflow)).

## Overview of cgpCaVEManWrapper workflow

Info about numbers of jobs in steps

![Detailed cgpCaVEManWrapper workflow](https://drive.google.com/open?id=0B-oOH-nkHkH6U1pSWWJRRG1mUzA)