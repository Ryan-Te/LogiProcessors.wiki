# This page will show you how to write your first program for these processors  

# Processor Setup:  
For this tutorial, we will use the 8 bit IO processor  
1. Place down the processor  
2. Connect the pegs and blots like this  
![Setup](https://ryan-te.github.io/Images/GitHub/LogiProcessers/Wiki-GettingStarted-Setup.PNG)  
Now we can move on to the code  
  
# Code:  
Now we will write the code  
1. Make a folder called `LP` inside the TUNG install folder (The One containing The Ultimate Nerd Game.exe)  
2. Inside the `LP` folder, make a file called `test.txt`  
3. Inside `test.txt` Write:  
```  
lda in  
sta out 0  
jmp 0  
```  
Now were almost done  
  
# Testing:  
Now, we will test the code!  
1. type `setCodeLoc LP/test.txt`  
2. turn on the peg labeled: "Update Code Loc" (This is a one time thing, after this you will only have to press a button to update the code on this processer unless you want to change the location of the code)  
3. Turn on the inverter clock  
4. turn on the input pegs, you should see the output mirror the input 
   
If that worked, you just made your first LogiProcessors script!  
If not, make sure you followed the tutorial correctly  
