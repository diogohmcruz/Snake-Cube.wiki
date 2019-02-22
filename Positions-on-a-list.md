As the representation is of a list, to obtain the position of the piece in the cube are used arithmetic methods. 
The values must be the same for every operation for the pieces to be valid.

## Valid Straight
To generate a valid straight in the cube the pieces must be along a direction:
* To check if the pieces are __along a line__ is used the quotient of position by dimension. For different rows in other layers, the value will be different, so this constraint is enough;
* To check if the pieces are __along a column__ is used the mod of position by dimension, and the quotient of position by dimension^2. The first guarantees that the pieces are in the same column, and the second that it’s the same layer;
* To check if the pieces are __along the layers__ is used the quotient of position by dimension^2.

## Valid Corner
To generate a valid corner, the pieces must change to a new direction:
* To __change line__, the position of the current piece must be as many spaces as dimension afar from the next position, and mod dimension and quotient dimension^2 must be the same for the positions;
* To __change layer__, the difference of positions from the current and next must be di-mension^2, and the positions mod dimension^2 must be the same;
* To __change column__, the positions difference must be 1, also the quotient of the positions by dimension must be the same.