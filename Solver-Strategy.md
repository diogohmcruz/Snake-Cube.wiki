This solver uses a strategy of constraints to narrow the possibilities of the final cube.

It starts by defining that all positions are distinct, in the cube there can't be an overlap of positions, and the domain of the cube will be the same range as the length of the snake provided.

After the initialization, it will start to constrain the cube according to the snake provided. The first and last piece aren't constrained, they can be anywhere, only the pieces with `1` and `2`, the _corners_ and the _straights_, are constrained. 

The algorithm, for every position of the snake, analyses the different routes it can take, having different analysis if it finds a _straight_ or a _corner_ in the snake.

## Straight
If it finds a _straight_, that means that at that position in the cube, the piece before and the piece after must form a straight line with the current piece.

As the cube is represented in a list, this means that the difference in the positions of the current piece and the piece before must be the same to the next piece.

𝑎𝑏𝑠(𝑐𝑢𝑟𝑟𝑒𝑛𝑡 − 𝑝𝑟𝑒𝑣𝑖𝑜𝑢𝑠) = 𝑎𝑏𝑠(𝑐𝑢𝑟𝑟𝑒𝑛𝑡 − 𝑛𝑒𝑥𝑡)

* If the difference is 1, that means that the pieces are in adjacent columns, and in the same row and same layer. To constrain is used the check of the same line;
* If the difference is the dimension of the cube, then the pieces are in adjacent rows, and in the same column and same layer, so is used the check of pieces along a column;
* If the difference is the dimension^2 of the cube, then the pieces are in adjacent layers, and in the same column and same row, so the check used is the along layers.

## Corner
On the other side, if it finds a _corner_, at that position of the cube, forming a straight line between the piece before and the current piece, and another straight line between the current piece and the next, there must be formed a 90º angle between the two lines. In the list of the cube that means that the difference between the current position and the previous must be different from the difference between the current position and the next.

𝑎𝑏𝑠(𝑐𝑢𝑟𝑟𝑒𝑛𝑡 − 𝑝𝑟𝑒𝑣𝑖𝑜𝑢𝑠) ≠ 𝑎𝑏𝑠(𝑐𝑢𝑟𝑟𝑒𝑛𝑡 − 𝑛𝑒𝑥𝑡)

For each case, there will be constrains.
* If the difference of the current and previous is 1, then the next can have a difference of dimension or dimension^2, this means that if the previous was in an adjacent column, the next can be on an adjacent line or layer.