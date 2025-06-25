### Architecture overview
There are two main ways to classify CPU architecture - memory architecture and instruction set architecture:
*  memory architecture describes how a CPU accesses data and instructions, and the two common types are Von Neumann and Harvard (see Table 1);
* instruction set architecture defines how instructions are designed and executed, and the two major types are RISC - Reduced Instruction Set Computer, and CISC - Complex Instruction Set Computer (see Table 2);

<table align="center"> <thead> <tr> <th>Feature</th> <th>Von Neumann</th> <th>Harvard</th> </tr> </thead> <tbody> <tr> <td>Memory</td> <td>Shared memory for data and instructions</td> <td>Separate memory for data and instructions</td> </tr> <tr> <td>Data/Instruction Path</td> <td>One single bus for both</td> <td>Two separate buses</td> </tr> <tr> <td>Speed</td> <td>Slower due to potential bottleneck</td> <td>Faster since data and instructions can be fetched at the same time</td> </tr> <tr> <td>Complexity</td> <td>Simpler hardware design</td> <td>Slightly more complex hardware</td> </tr> <tr> <td>Usage</td> <td>Most general-purpose computers (PCs)</td> <td>Microcontrollers, DSPs, embedded systems</td> </tr> </tbody> </table> <p align="center">Table 1. Von Neumann vs Harvard architecture</p>
<br>

<table align="center"> <thead> <tr> <th>Feature</th> <th>RISC (Reduced Instruction Set Computer)</th> <th>CISC (Complex Instruction Set Computer)</th> </tr> </thead> <tbody> <tr> <td>Instruction Set</td> <td>Small and simple</td> <td>Large and complex</td> </tr> <tr> <td>Execution Time</td> <td>Most instructions take 1 clock cycle</td> <td>Some instructions take multiple cycles</td> </tr> <tr> <td>Code Size</td> <td>Larger (more instructions needed)</td> <td>Smaller (each instruction does more)</td> </tr> <tr> <td>Hardware Complexity</td> <td>Simpler and easier to design</td> <td>More complex hardware</td> </tr> <tr> <td>Performance Focus</td> <td>Speed and efficiency</td> <td>Functionality and compact code</td> </tr> <tr> <td>Examples</td> <td>ARM, RISC-V</td> <td>Intel x86, AMD</td> </tr> </tbody> </table> <p align="center">Table 2. RISC vs CISC</p> <br>

### Implementation in the project
This CPU follows the Harvard architecture (Figure 3), which means:
* instruction memory and data memory are separate;
* the CPU fetches instructions from one memory and reads/writes data from another;
* both memories are 12-bit addressable, with up to 4096 lines each. 

This allows sometimes faster and more predictable execution, since fetching an instruction doesn't interfere with data access.

<p align="center"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Harvard_architecture.svg/960px-Harvard_architecture.svg.png" width="500" alt="Harvard architecture overview"></p>

<p align="center">Figure 3. Harvard architecture overview</p>

Harvard architecture avoids memory bottlenecks. This separation makes the design:
* simpler to implement in hardware;
* more efficient in fetching and executing instructions;
* safer, as code and data cannot accidentally overwrite each other.

