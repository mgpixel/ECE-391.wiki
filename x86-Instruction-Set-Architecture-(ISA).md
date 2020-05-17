Note: A good guide to x86 coding from [yale](https://www.cs.yale.edu/flint/cs421/papers/x86-asm/asm.html), also note the guide and class use 32-bit AT&T syntax.

The 6 main registers you use to manipulate data are **EAX, EBX, ECS, EDX, EDI, ESI,** which are similar to the registers in LC-3 (**R1, R2, R3**...).
<p align="center">
  <img width="400" height="300" src="https://user-images.githubusercontent.com/23409062/82157707-c3e73c00-9848-11ea-927c-724e8b7c4634.PNG">
</p>

4 of the registers (ones that end in X) can also be accessed with more granularity, with the 8 bit (**AH, AL**) and 16 bit (**AX**) registers of **EAX** as examples. You can also manipulate **ESP** (top of stack pointer) and **EBP** (base of stack pointer).
<p align="center">
  <img width="300" height="150" src="https://user-images.githubusercontent.com/23409062/82159084-715e4d80-9851-11ea-9679-70d8b3710994.gif">
</p>
