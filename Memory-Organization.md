### Memory and Instruction Flow 
The CPU does not store programs or large amounts of data inside itself. Instead, it works closely with main memory to get the instructions and data it needs to operate.


When a program runs, the instructions are stored in main memory at specific addresses. The CPU uses the Program Counter (PC) to keep track of the address of the current instruction (see Figure 4).
To access instruction memory:
1. The CPU reads the address from the Program Counter. 
1. It sends this address over the address bus to memory. 
1. Memory responds by sending the instruction at that address back over a bus. 
1. The instruction is (virtually) stored in the Instruction Register (IR) so the CPU can process it. In reality, this CPU implements no pipelining and every instruction gets consumed in clock cycle, therefore no IR register is required.

<p align="center"><img src="https://github.com/user-attachments/assets/4a27ef93-f5ed-4557-88b6-2e0e4a623227" width="300" alt="How the CPU Accesses Instruction Memory"></p>

<p align="center">Figure 4. How the CPU Accesses Instruction Memory</p>

1. Instruction Memory: dedicated memory for storing CPU instructions.
* Addressing: Utilizes 12 bits of addressing.
* Capacity: Supports up to 4096 instruction lines (due to addressing lines).
2. Data Memory: separate memory for storing data manipulated by the CPU.
* Addressing: Also uses 12 bits of addressing, allowing access to 4096 data locations.

