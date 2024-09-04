# About Chess0,1.py
The positions of the pieces are saved in four lists, two for each colour.

The render() function goes to each square and cycles through the lists. If it finds a piece with coordinates that match the current square it is checking, it prints it out and moves on. If there are no pieces on that square, it moves on.