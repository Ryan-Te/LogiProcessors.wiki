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

WIP!!!