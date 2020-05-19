Note: A good guide to x86 coding from [yale](https://www.cs.yale.edu/flint/cs421/papers/x86-asm/asm.html), also note the guide and class uses 32-bit AT&T syntax.

## Registers
The 6 main registers you use to manipulate data are **EAX, EBX, ECS, EDX, EDI, ESI,** which are similar to the registers in LC-3 (**R1, R2, R3**...).
<p align="center">
  <img width="400" height="300" src="https://user-images.githubusercontent.com/23409062/82157707-c3e73c00-9848-11ea-927c-724e8b7c4634.PNG">
</p>

From the [x86 wikibook](https://en.wikibooks.org/wiki/X86_Assembly/X86_Architecture), the naming of registers are are as follows (note I add an E at the start since they're technically extended from 16 bit):

1. Accumulator register (**EAX**). Used in arithmetic operations
2. Counter register (**ECX**). Used in shift/rotate instructions and loops.
3. Data register (**EDX**). Used in arithmetic operations and I/O operations.
4. Base register (**EBX**). Used as a pointer to data (located in segment register DS, when in segmented mode).
5. Stack Pointer register (**ESP**). Pointer to the top of the stack.
6. Stack Base Pointer register (**EBP**). Used to point to the base of the stack.
7. Source Index register (**ESI**). Used as a pointer to a source in stream operations.
8. Destination Index register (**EDI**). Used as a pointer to a destination in stream operations.

Since you have a limited number of registers to work with compared to variables in other languages, this can be helpful in organizing your code, but you can choose to ignore the naming conventions, nothing really stopping you besides having to debug your own program. **Some important things to note**:
* **EAX** is used to hold the return value for a function
* **EBX, ECX, EDX** have no guarantees that a function will keep them intact, so make sure to save them if you need their original data before calling a function not made by you


4 of the registers (ones that end in X) can also be accessed with more granularity, with the 8 bit (**AH, AL**) and 16 bit (**AX**) registers of **EAX** as examples. You can also manipulate **ESP** and **EBP** either manually or through push and pop instructions.
<p align="center">
  <img width="300" height="150" src="https://user-images.githubusercontent.com/23409062/82366419-c62bd080-99d7-11ea-9f0c-6eeb677dfb70.gif">
</p>
