# Compilation
The BoB compiler has three tasks, which it performs in this order:

* Split plaintext into belt and program definitions
* Record machine identifiers and code in the program definition
* Convert belt definition into world tiles, compile machines, configure i/o

## Step one
In the first step, it splits the plain text into the belt and program definitions. Every line it reads until the start of the program definition is considered part of the belt definition. The program definition starts at the first line that contains a colon (`:`).

## Step two
Secondly, it compiles the program definition. Even though the program definition contains brainfuck code, this code isn't compiled until step 3. What the compiler does in this step is relatively simple: it reads through the program definition, line by line, storing the machine identifier and the plaintext brainfuck code.

## Step three
And finally, it creates the world and populates it using the belt definition. This step is the most complex, because it involves the compilation of all the machines. While compiling the belt definition, it creates a 2D world array to store the type of each tile and a 1D array to store machine objects. The machine objects array is simply to hold references to each machine - machine positions are store in the world array. The world array is as wide as the longest line in the belt definition, and as tall as the belt definition itself.

Whenever the compiler encounters a machine in the belt definition, it matches it to its brainfuck code in the program definition and creates a new machine object with that code, which is then placed in the machine array. The machine will then compile its code.