Registers are small, ultra-fast storage units located inside the CPU. They are used to temporarily hold data that the CPU needs right away while performing operations. 


### Key characteristics:
* very fast: much faster than RAM, since they are built directly into the processor;
* very limited in number: most CPUs have between 8 and 32 general-purpose registers;
* small in size: typically hold one word of data (e.g. 8, 16, or 32 bits depending on CPU design).

Registers help the CPU work efficiently. Instead of constantly reading and writing to slower RAM, the CPU keeps important data like: operands (numbers to calculate with), addresses, intermediate results, return values from functions, etc.

### Types of registers
<table align="center">
  <thead>
    <tr>
      <th>Register Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>General-purpose registers</td>
      <td>Used for data manipulation during calculations and logic operations</td>
    </tr>
    <tr>
      <td>Program Counter (PC)</td>
      <td>Holds the address of the next instruction to fetch</td>
    </tr>
    <tr>
      <td>Instruction Register (IR)</td>
      <td>Stores the current instruction being executed</td>
    </tr>
    <tr>
      <td>Accumulator (in simpler CPUs)</td>
      <td>A common register used for arithmetic operations</td>
    </tr>
    <tr>
      <td>Status Register / Flags</td>
      <td>Stores information about the result of operations (e.g. zero, negative, carry, overflow)</td>
    </tr>
  </tbody>
</table>

<p align="center">Table 3. Register Types</p>

In this project, the CPU features a set of general-purpose and reserved registers: 
* general purpose registers (R3-R15): these 13 registers are available for general data storage and manipulation by the program; 
* reserved registers (R0, R1, R2): these three registers are reserved for specific system functionalities or internal CPU operations and should not be directly used by application programs.

### Program Counter (PC) 
The Program Counter (PC) is a special-purpose register that holds the memory address of the next instruction to be executed. In this architecture, the PC increments by 2 after fetching an instruction, assuming instructions are 2 units in length (e.g., 2 bytes or 2 words).

