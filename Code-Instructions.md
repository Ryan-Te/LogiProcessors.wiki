# This page shows you all the instructions available in this mod   
* (whatever)D Means its optional with D being the default value if there is  
* {what, ever} Means you can choose between those things  
* number Means a integer between 0 and 255  
* memLocation Means a location in the internal memory (0 - 15)  
* port Means an input or output port (range depends on the # of CPU ports)  
* a = A Register  
* b = B Register  
* flags = Flags Register  
* mem = Internal Memory  
* in = Input Ports  
* out = Output Ports  
  
# Memory Management  
* LDA {b, in, flags, pc, mem, number} ({memLocation, port}) Loads the A register with the specified value  
* STA {b, out, mem} {memLocation, port}) Stores the A register to the specified location  
* LDB {a, in, flags, pc, mem, number} ({memLocation, port}) Loads the B register with the specified value  
* STB {a, out, mem} {memLocation, port}) Stores the B register to the specified location  

# ALU Instructions (All of these change the flags)  
* ADD {a, b, number} {a, b} Adds the value of the first operand to the second  
* SUB {a, b, number} {a, b} Subtracts the value of the first operand from the second  
* ADC {a, b, number} {a, b} Adds the value of the first operand  plus the carry flag to the second  
* SUC {a, b, number} {a, b} Subtracts the value of the first operand  plus the carry flag from the second   
* OR {a, b, number} {a, b} Does a logical OR with the 2 operands  
* NOR {a, b, number} {a, b} Does a logical NOR with the 2 operands  
* AND {a, b, number} {a, b} Does a logical AND with the 2 operands  
* NAND {a, b, number} {a, b} Does a logical NAND with the 2 operands  
* XOR {a, b, number} {a, b} Does a logical XOR with the 2 operands  
* XNOR {a, b, number} {a, b} Does a logical XNOR with the 2 operands  
* SHL {a, b} Shifts all the bits in the first operand left by 1 bit, lowest bit is discarded  
* SHR {a, b} Shifts all the bits in the first operand right by 1 bit, highest bit is discarded  
* ROL {a, b} Shifts all the bits in the first operand left by 1 bit, carry goes into the highest bit and the lowest bit goes into the carry  
* ROR {a, b} Shifts all the bits in the first operand right by 1 bit, carry goes into the lowest bit and the highest bit goes into the carry  

# Jumping Instructions
* JMP {a, b, number} Jumps to the location in the first operand  
* JMC {a, b, number} JMP if the carry flag is on  
* JMZ {a, b, number} JMP if the zero flag is on  
* JMO {a, b, number} JMP if the signed overflow flag is on  
* JMS {a, b, number} JMP if the signed zero flag is on  
* JMN {a, b, number} JMP if the signed negative flag is on  