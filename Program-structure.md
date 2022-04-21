# Program structure
## Program space
A program in Rings consits of a 2d space divided into rings. The amount of rings can be infinite, although it is restricted to the starting amount.

A cell in a ring is called a **bead**. A bead can hold a single signed char value (-128 to 127).

All the instructions are writen in the program space. An operator is represented by a corresponding char value.
## Relative Positions
Bead position is represented by 2 integers: ring number and position in the ring (starting from the upper-right corner).

***

* The next bead is a bead with the position equal to:
* * (pos + 1) % (ring * 8) if the direction is clockwise
* * (pos - 1) % (ring * 8) if the direction is counterclockwise

***

* An upper bead is a bead that (if on the 2d grid) is a neighbouring bead on top of this bead.
* A below bead is a bead that (if on the 2d grid) is a neighbouring bead below of this bead.
* A right bead is a bead that (if on the 2d grid) is a neighbouring bead to the right of this bead.
* A left bead is a bead that (if on the 2d grid) is a neighbouring bead to the left of this bead.

***

* An outer bead is a neighbouring bead located on the closest outer ring.
* An inner bead is a neighbouring bead located on the closest inner ring.

***

* For a bead located on the corner of the ring, outer, inner and this bead lie on a diagonal.
* For a bead located at ring 0, the inner and the outer bead is itself.

***

## Pointer
Pointer points at a specific bead in the program. Pointer starts at ring 0.

Each iteration pointer checks if a value the pointer points at is an operator and if it is, it executes corresponding operator.

After executing an operator if pointer did not move during the operator execution, it will go to the next bead in the ring.
