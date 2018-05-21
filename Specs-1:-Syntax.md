# Syntax
BoB has a very simple language structure. All programs are split into two parts, those being the belt definition and the program definition, which both have their own structure and syntax.

![Belts on the top, programs on the bottom](https://i.imgur.com/y6x0dil.png)

## The belt definition
The belt definition is laid out in a grid that is converted into a 2D 'world' during compile time. In it, any character can be used and the program will compile. The program will not compile if the belt definition is blank or does not meet the requirements.

There are two groups of characters in the belt definition: the reserved characters (`AV<>+io` and space, case sensitive) and the machine characters (the rest of Unicode). During compile time, any reserved characters are turned into tiles corresponding to their function, and machine characters are matched with their code and compiled into machines. When compiling into world space, it is important that all characters contribute to alignment no matter what their width is - a zero-width space, a space and a tab all count as one grid unit. The only characters which do not compile into world space are newline and EOF.

Here is a table of reserved character functions during runtime:

Char | Name | Function
---|---|---
Space | Void | Any data on this tile will be destroyed.
`A` | Up arrow | Any data on this tile will be sent upwards one tile if there is space.
`V` | Down arrow | Same as the up arrow, except it sends data down one tile.
`>` | Right arrow | Sends data right.
`<` | Left arrow | Sends data left.
`+` | Bridge | Data placed on it is "boosted" by an extra tile - when an up arrow moves data onto a bridge, it will move another tile, placing it directly above the bridge (in the same evaluation). Under no circumstances should any data end up directly on a bridge at the end of a tick. Data that does is destroyed.
`i` | Input | Data from the input buffer will be placed on this tile if there is space. This tile compiles into an arrow, the direction of which depending on any adjacent arrows facing directly away from it. Compilation will fail if there is more than one adjacent arrow facing directly away from this tile. Compilation will also fail if there is more than one occurrence of this character in the belt definition.
`o` | Output | The only required character. Any data placed on it is written to the output stream, then destroyed. Compilation will fail if there is not exactly one occurrence of this character in the belt definition.

Compilation will fail if any machine character cannot be matched to its occurrence in the program definition. Multiple occurrences of the same machine character are allowed, and will be matched up to the same code in the program definition (they will compile into separate machines, however).

## The program definition
The program definition contains the code for any machines present in the belt definition. The program definition starts when any character in a line is `:`. As all machines are one grid space wide and thus one character in the raw text, their identifiers are one character as well.

Every line in the program definition follows a standard form of `identifier:code`, where the identifier is one character, followed immediately by a colon (`:`), followed by the machine's brainfuck code. Any non-reserved belt character is allowed in the identifier. Only `:` is allowed as the second character. Any text after the `:` must only contain `+-<>[]wasdWASDijkl` (case sensitive). If any line in the program definition does not meet these requirements, the program will fail to compile.