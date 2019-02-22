### Input
In this program, the main predicate is `snake_cube(+Snake, +Mode)`.
This predicate receives a `Snake` to generate solutions, and `Mode` defines if the user wants all the solutions possible or just one.

The snake must be in the format of a list, with values of `1`, `2`, or `3`.
* `1` represents a straight;
* `2` represents a corner;
* `3` represents an end of the snake.

As such, every snake must have two `3`, one for the beginning and one for the end.

To get a cube, the length of the snake should be a __cubic number__, for example, to get a cube with side __3__, the snake should have a length of __27__.

The program will solve a snake with a length that isn't a cubic number, but the user must pay attention to the dimension that the solution has to be sure if the snake that he used is of the dimension he wanted. 
There are snakes that are impossible to solve. 
Those won't be able to run the program, it will be the user that has to provide a valid snake.

The values of the `Mode` can be `one` or `all`. 
The user shouldn't break the execution of the program because it will make the program not close the stream where it is writing so plan the Mode to use.

### Output
The solver will generate a number of solutions according to `Mode`.

The solutions of the puzzle have the format of a list. The list positions represent a position in the final cube. The value of the position represents the order in which the positions of the cube will be visited.

The program generates a _SnakeCubeSolutions.txt_ file in the working directory in which it will write the snake it analyzed, as well as its dimension, the mode used, and the solutions.