Now, we need to enforce the chess rules so that _ahem_ players can't cheat. To do this, we need to add in the all the specific movement rules for each individual pieces.

## OOP Inheritance

Recall that we have created a set of classes for all the chess pieces (`Pawn`, `Rook`, `Knight`, etc..). This is where the benefit of all these classes inheriting from a base `Piece` class comes in. We can now specify different rules for each type of chess piece, while accessing them through the same function call. Here'w how we do it:
```py
class Piece:
  # ...
  def possible_moves(self):
    # Find all possible moves for a piece

class Pawn(Piece):
  def possible_moves(self):
    # Find all possible moves for a 'Pawn'

# ...
```
When you call `piece.possible_moves()`, if `piece` is an instance of `Pawn`, it will automatically call the `possible_moves` function in the `Pawn` class.

## Implementing Rules

### Knight

Let's first start with Knight's movements, because they are relatively straightforward without too many variations in their movements.

![image](https://github.com/HackMelbourne/DecodED4-Chess/assets/77240633/2bd04862-6b63-40b0-9d9d-797d57373008)

A Knight can move in an "L" direction, in all 8 directions. Since the available moves for a Knight is always the same relative to its original position, we can hard code these directions. From all the 8 possible positions for a Knight to move to, we then need to filter out positions that are _out of bounds_, and positions that are _occupied by an allied piece_. 

Here's an implementation of a Knight's possible moves:
```py
class Knight(Piece):
    def possible_moves(self, position: BoardCoordinates) -> list[BoardCoordinates]:
        MOVES = ((-2, -1), (-2, 1), (-1, -2), (-1, 2), (1, -2), (1, 2), (2, -1), (2, 1))
        piece = self.board.get_piece_at(position)
        legal_moves = []

        if piece is None:
            raise InvalidPiece

        for x, y in MOVES:
            destination = BoardCoordinates(position.row + y, position.col + x)
            if destination.is_in_bounds() and destination not in self.board.occupied(piece.color):
                legal_moves.append(destination)

        return legal_moves
```

### Generic rule (Rook, King, Queen, Bishop)

Some movement rules are common to multiple chess pieces, such as being able to move in the x or y direction (Rook, Queen, King), or being able to move diagonally (Bishop, Queen, King). For these rules, it is beneficial to have a common function that handles these kinds of movements so that we don't need to do the same thing in multiple places.

To allow for a function to be re-used in multiple classes, we can create the function within the base class `Piece`. This allows all of its subclasses to use this function, while also having access to each class' variables. We can create a function that gives us all possible moves, based on us specifying whether we want orthogonal movements and/or diagonal movements, with the maximum possible distance for the movement. So for example, a Rook would want _orthogonal movement_ with a maximum distance of 8 (the size of the board), while a King would want _orthogonal and diagonal_ movements, with a maximum distance of 1.

Here's how we create the function:
```py
class Piece:
    # ...
    def generic_moves(self, position: BoardCoordinates, orthogonal: bool, diagonal: bool, distance: int) -> list[BoardCoordinates]:
        orth = ((-1, 0), (0, -1), (0, 1), (1, 0))
        diag = ((-1, -1), (-1, 1), (1, -1), (1, 1))
        legal_moves = []  # All legal positions the piece can move to

        directions = ()   # All possible directions the piece is allowed to move in
        if orthogonal and diagonal:
            directions = diag+orth
        elif diagonal:
            directions = diag
        elif orthogonal:
            directions = orth
    
        for x, y in directions:
            collision = False
            for step in range(1, distance + 1):
                # Check positions in the current (x, y) direction progressively, until the maximum distance
                if collision:
                    break
    
                destination = BoardCoordinates(position.row + step * y, position.col + step * x)
                if destination not in (self.board.occupied("white") + self.board.occupied("black")):
                    legal_moves.append(destination)
                elif not destination.is_in_bounds() or destination in self.board.occupied(self.color):
                    collision = True
                else:
                    # A piece cannot move past an opponent's piece, it must eat it first
                    legal_moves.append(destination)
                    collision = True
                    
        return legal_moves
```

Then, to implement all the movement code in each of `Rook`, `Bishop`, `King`, and `Queen`, we just need to call this function with the appropriate parameters for each piece type.

For example, for the `Queen` piece, which can move orthogonally and diagonally for up to 8 steps, its `possible_moves` function is:
```py
from .constants import BOARD_SIZE

class Queen(Piece):
    def possible_moves(self, position: BoardCoordinates):
        return super().generic_moves(position, True, True, BOARD_SIZE)
```

Try implementing this function for `Rook`, `Bishop`, and `King`.

### Pawn

Finally, we are left with the most basic (but also most complicated) piece, the Pawn. While it may seem that the pawn is quite simple - you only move one step forward at a time, there are way much more going on, making implementing the movement rules for it can be quite complicated. Additionally, the direction of pawns in opposing teams can only move in different directions, which also makes finding their possible moves slightly more complicated. On top of the basic one step at a time rule, here are 2 additional rules for Pawn movements that we will implement:

1. When a pawn is at its home row, it can move forward by either 1 or 2 steps.
2. A pawn can only capture an opponent if the opponent is diagonally in front of the pawn.

There are also additional rules for Pawn movement, such as [en passant](https://blog.chesshouse.com/en-passant-in-chess-why-the-move-was-invented-and-how-its-played), which we will not implement for now. You can try to implement this as an exercise after this workshop.

```py
class Pawn(Piece):
    # ...
    def possible_moves(self, position: BoardCoordinates):
        if self.color == "white":
            home_row = 1
            direction = 1
            enemy = "black"
        else:
            home_row = 6
            direction = -1
            enemy = "white"
            
        legal_moves = []
        blocked = self.board.occupied("white") + self.board.occupied("black")
        forward = BoardCoordinates(position.row + direction, position.col)
        
        # Can we move forward?
        if forward.is_in_bounds() and forward not in blocked:
            legal_moves.append(forward)
            if position.row == home_row:
                # If pawn in starting position we can do a double move
                double_forward = BoardCoordinates(forward.row + direction, forward.col)
                if double_forward.is_in_bounds() and double_forward not in blocked:
                    legal_moves.append(double_forward)

        # Attacking
        for a in range(-1, 2, 2):
            attack = BoardCoordinates(position.row + direction, position.col + a)
            if attack.is_in_bounds() and attack in self.board.occupied(enemy):
                legal_moves.append(attack)
        
        return legal_moves
```

### Implement Dependencies

You'll realise that there is one function that we haven't implemented yet: `board.occupied`. This function, as you might guess, returns a list of all board coordinates that is occupied by the given player's colour. We can implement that function in `board.py` like so:

```py
# board.py

class Board:
    def occupied(self, color: str) -> list[BoardCoordinates]:
        """
            Return a list of coordinates occupied by `color`
        """
        result = []
        if color not in ("black", "white"):
            raise InvalidColor

        for coord in self.state:
            if self.state[coord].color == color:
                result.append(coord)

        return list(map(letter_to_board_coords, result))  # remember to import `letter_to_board_coords` from `utils`
```

Finally, we're done with implementing all these rules for each chess piece. We can now move on to _enforcing_ these rules in our game.

## Enforcing Chess Rules

To start with, we can easily enforce these rules by checking if a player's destination is among a piece's `possible_moves`:

```py
class Board:
    # ...
    def move(self, p1: BoardCoordinates, p2: BoardCoordinates):
        """Makes a move from position p1 to p2"""
        moved_piece = self.get_piece_at(p1)
        dest_piece = self.get_piece_at(p2)

        if self.player_turn != moved_piece.color:
            raise NotYourTurn("Not " + moved_piece.color + "'s turn")

        # Verify a player's move
        enemy = self.get_opponent(moved_piece.color)
        possible_moves = moved_piece.possible_moves(p1)

        if p2 not in possible_moves:
            raise InvalidMove

        self._do_move(p1, p2)
        self._finish_move(moved_piece, dest_piece, p1, p2)
```

You can now try running the game and you'll see that you cannot make illegal moves in the game anymore.

## Check

When making a move, you will need to test whether that move will result in you being in a check position. If it will, you cannot make said move and must make a move that will get you out of your check position. While we're at it, we can also easily implement checkmate and draw. To do this, you can add to the `move` function that we edited earlier:
```py
class Board:
    # ...
    def move(self):
        # ...
        
        # If enemy has any moves look for check
        if self._all_possible_moves(enemy) and self.is_in_check_after_move(p1, p2):
            raise Check
        if not possible_moves and self.is_in_check(moved_piece.color):
            raise CheckMate
        elif not possible_moves:
            raise Draw
```

As you can see, there are a couple of functions that are not implemented: `_all_possible_moves()`, `is_in_check()` and `is_in_check_after_move()`
- `_all_possible_moves` gets all the possible moves for a piece of a given colour:
```py
class Board:
    # ...
    def _all_possible_moves(self, color: str):
        """Returns a list of `color`'s possible moves. Does not check for check."""
        if color not in ("black", "white"):
            raise InvalidColor

        result = []
        for coord in list(self.state.keys()):
            if (self.state[coord] is not None) and self.state[coord].color == color:
                moves = self.state[coord].possible_moves(letter_to_board_coords(coord))
                if moves:
                    result += moves
        return result
```
- `is_in_check()`, as its name suggests, checks whether the player of the given colour is in a "check" position. To do this, we will also need the player's king position, and check if that position is within one of their opponents possible legal moves:
```py
class Board:
    # ...
    def is_in_check(self, color: str) -> bool:
        self._verify_color(color)
        king_location = self._get_king_position(color)
        opponent = self.get_opponent(color)
        return king_location in self._all_possible_moves(opponent)

    def _get_king_position(self, color: str) -> str:
        for pos in list(self.state.keys()):
            if self.is_king(self.state[pos]) and self.state[pos].color == color:
                return pos
```
- For `is_in_check_after_move`, we just need to make 1 move, and check if that move makes `is_in_check` true:
```py
class Board:
    # ...
    def is_in_check_after_move(self, p1: BoardCoordinates, p2: BoardCoordinates) -> bool:
        tmp = deepcopy(self)
        tmp._do_move(p1, p2)
        return tmp.is_in_check(self.get_piece_at(p1).color)
```

Aaand...There you go! That's most of a chess game being implemented. There's obviously many many more rules that we have not implemented yet, but these rules are the very very basics for a chess game and this workshop has also (hopefully) armed you with the skills needed to implement those other features.

Thank you for staying till the end of the workshop!

