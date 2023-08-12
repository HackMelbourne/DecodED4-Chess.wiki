Welcome to Part 2! By now, you should have an application that shows a starting chess board. If you try to interact with it, you'll realise that your inputs aren't doing anything at all, we will need to work on that. By the end of this part, your user inputs would do things, you will be able to use mouse clicks to move your chess pieces.

## Defining some errors

In chess there are a bunch of rules for each piece's movement. So, it's a good idea to define some custom errors to display whenever an invalid action is performed, even if we won't be using it immediately.

```python
# board.py

class ChessError(Exception): pass
class InvalidCoord(ChessError): pass
class InvalidColor(ChessError): pass
class InvalidMove(ChessError): pass
class Check(ChessError): pass
class CheckMate(ChessError): pass
class Draw(ChessError): pass
class NotYourTurn(ChessError): pass
```

The purpose of these error are just to let us know _which_ error happened, so we don't need to define any custom behaviour for each error.

## Updating the Board State

As you would know, the displayed chess board merely reflects what our "internal" board state is, i.e. what's being stored in `Board.state`. Therefore to get the chess board to change based on user input, we need to first provide a way for our `Board` class to update its `state` variable. We will do this in a new function, `move()`, within the `Board` class. This function "moves" a piece in a board from one location to another, so naturally it will need to take the starting coordinate and the destination coordinate as arguments.

```python
def move(self, starting: BoardCoordinates, destination: BoardCoordinates)
```

The move function will first need to check if the correct player is moving, before actually performing the move action. So, here would be a good place to use one of the error that we have [defined earlier](#Defining-Some-Errors), `NotYourTurn`. Here is an implementation of the `move` function:

```python
# board.py

class Board:
  # ...

  def move(self, p1: BoardCoordinates, p2: BoardCoordinates):
    """Makes a move from position p1 to p2"""
    moved_piece = self.get_piece_at(p1)
    dest_piece = self.get_piece_at(p2)

    if self.player_turn != moved_piece.color:
      raise NotYourTurn("Not " + moved_piece.color + "'s turn")

    self._do_move(p1, p2)       # Update the board's state
    self._finish_move(p1, p2)   # Perform post-move actions (such as changing players, logging, etc.)

  # ...
```

You may realise that some of these functions are not implemented yet, so we'll need to work on them now.

### _Actually_ updating the board state

Ok, now let's actually change the `state` variable of the `Board` class. From the `move()` function, we know that we are calling another function called `self._do_move()` to update the board state, so let's do that.

What does updating a board's state entail?

1. Getting the `Piece` that's actually being moved
2. Changing the piece at the destination location to be the `Piece` that's moved
3. Removing the piece at the starting location

> Remember that the board's state is a dictionary with the coordinate as key and piece as value.

```python
# board.py

class Board:
  # ...

  def _do_move(self, p1: BoardCoordinates, p2: BoardCoordinates):
    """Move a piece without validation"""
    moved_piece = self.get_piece_at(p1)
    self._update_coord_piece(p1, None)
    self._update_coord_piece(p2, moved_piece)

  def get_piece_at(self, coord: BoardCoordinates) -> Piece:
    """Find the piece in board with coordinates `coord`"""
    pos = str(coord)
    return self.state[pos]

  def _update_coord_piece(self, coord: BoardCoordinates, piece: Piece | None):
    """
    Update board state with the piece and coordinate.
    """
    pos = str(coord)
    if piece is None:  # Coordinate is unoccupied
      del self.state[pos]
    else:
      self.state[pos] = piece

  # ...
```

