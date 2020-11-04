# This is some info about the processors in this mod  
  
# IO Ports:  
This mod has different types of CPUs, each with a different amount of IO ports  
They come in sizes of 2 bits, 4 bits, 8 bits and 2 ports of 8 bits  
  
Each port internally is 8 bits  
CPUs with less than 8 bits use the lower order bits 
CPUs with more than 1 port distinguish the ports by a number (NOTE: all ports use numbers, putting in no number uses port 0)  
  
## Extra pegs:  
Reset Processor / Update Code: Turning this peg on will update the code the processor is running, then wipe all internal memory.  
Update Code Location: Sets the new location to get code from to the file you set using `setCodeLoc` and then does what `Reset Processor / Update Code` does.  
Clock: Does a processer clock cycle whenever this peg's state changes  
  
  
# Internal Specs:  
## Memory: (All memory can store values from 0 - 255)  
1. A Register  
2. B Register  
3. Flags Register  
4. Program Counter
5. 16 Byte Internal Memory
  
## Flags  
1. Carry  
2. Zero  
3. Signed Overflow  
4. Signed Zero  
5. Signed Negative  
  
## Other Specs:  
* Up to 256 lines of code