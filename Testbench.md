It's a simulation-only module that:
* generates a clock and reset;
* instantiates the CPU design;
* monitors internal signals like program counter (PC), registers, instruction, and memory; 
* displays all these values in a readable way (with ASCII art and formatted output);
* helps verify if the CPU executes instructions correctly.

We use testbench to: 
* debug and validate the CPU behavior in a controlled simulation;
* track internal states (registers, flags, memory) across clock cycles; 
* detect bugs, for example, incorrect instruction execution, faulty ALU behavior, or wrong jump/branch logic;
* provide a summary of whether the program executed correctly;
* generate a waveform (.vcd file) for viewing signal transitions in tools like GTKWave.

​​What else can this be used for? 
* Performance analysis - measure cycles taken to complete instructions or loops. 
* Regression testing - add multiple test programs and check outcomes. 
* Documentation – demonstrates how to use and verify the CPU.

