# About Chess0,1.py
The positions of the pieces are saved in four lists, two for each colour.

The render() function goes to each square and cycles through the lists. If it finds a piece with coordinates that match the current square it is checking, it prints it out and moves on. If there are no pieces on that square, it moves on.

# About Chess0,2.py
The positions of the pieces are no longer saved in lists, and instead saved in lists corresponding to a class.

The white_pieces and black_pieces lists saves all of the objects in the Pieces class.

The Pieces class has 5 attributes:
- posX (the x position of the piece)
- posY (the y position of the piece)
- piece (what piece the piece is)
- code (short form name of the piece to be shown on screen)
- state (for king: if it's being checked or its safe, for others: if it's alive or dead)

# Preview Chess0,3.py
Basic movement mechanics will be added