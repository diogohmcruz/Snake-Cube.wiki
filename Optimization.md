This method would return any solution possible. 
That means that a rotation of the cube would be a different solution.

To try to not retrieve solutions that are rotations of another solution it was implemented an optimization that consists of defining the first and second piece. 
The first piece must be in the first layer, it must be at or below the matrix diagonal, and it must be at or before the mid of the matrix. 
The other positions of the matrix are rotations of these. 
The second piece can never be at a position below of the first because that is a rotation of a position that is after.