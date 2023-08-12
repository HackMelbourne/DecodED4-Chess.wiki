Welcome to Part 2! 

By now, you should have an application that shows a starting chess board. If you try to interact with it, you'll realise that your inputs aren't doing anything at all, we will need to work on that. By the end of this part, your user inputs would do things, you will be able to use mouse clicks to move your chess pieces.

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
    self._finish_move(moved_piece, dest_piece, p1, p2)   # Perform post-move actions (such as changing players, logging, etc.)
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

### Post-move actions

After making a move, there may be various actions that we want to perform, such as setting who's supposed to go next, counting moves, or checking for check. We will be creating a `_finish_move()` function that does all these things. For now, this function only selects the next player and prints out the most recent move. However, the existence of this function makes it easy for you to extend any functionality in the future.

```python
# board.py

class Board:
  # ...
  def _finish_move(self, player: Piece, dest: Piece, p1: BoardCoordinates, p2: BoardCoordinates):
    enemy = self.get_opponent(player.color)
    self.player_turn = enemy
    abbr = player.abbreviation

    if dest is None:
      movetext = abbr + p2.letter_notation().lower()
    else:   # a Piece is captured
      movetext = abbr + "x" + p2.letter_notation()

    print("move: " + movetext)

  def get_opponent(self, color: str):
    if color == "white":
      return "black"
    return "white"

  # ...
```

We are now done with the actions required to update the `Board` class's internal state. Now, let's move on to handling user interactions and updating the GUI.

## Handling User Inputs

We need to define a function that runs whenever a mouse click occurs. Let's name this function `click()` and put it within our `BoardGui` class. For now, we can have our function do nothing except print out a message telling us a mouse click has happened.

```python
# gui.py

class BoardGui(tk.Frame):
  # ...

  def click(self, event: tk.Event):
    print("Mouse Clicked")
```

### Registering the handler function

To "register" this function to run on every mouse click, we need to "bind" it to the canvas. I know that was a lot of jargon, but just take my word for it.

```python
# gui.py

class BoardGui(tk.Frame):
  def __init__(self, ...):
    # ...

    self.canvas.bind("<Button-1>", self.click)
```

Basically, this line of code ensures that our `click` function within this class is run every time a mouse click happens on the chess board. If you want to learn more about this, you can read the documentation **insert docs link here**. 

Now, you can try running the program. Whenever you click in the chess board, the message "Mouse Clicked" will be printed to the terminal.

### Interpreting the click

Now that we have a way to make a function to run every time a mouse clicks, we need to also know _where_ the mouse clicked so that we know what piece it clicked and where the click piece is going to go to.

Recall that our `click` function took an `event` argument, this argument gives us all the information we need about the mouse click that happened. Here are some of the information that we can get from this argument:

* `event.widget.master.square_size`: Size of a singular square in the chess board
* `event.x`: x-coordinate of the mouse click
  * Using this and the square size, we can get the column number of the click
* `event.y`: y-coordinate of the mouse click
  * Using this and the square size, we can get the row number of the click

For every chess move we need two clicks: 

1. Select which piece we want to move
2. Select where we want the _selected_ piece to move to. 

So, our `click` function needs a way to know whether the click is the first click or the second click, so that it can perform the different actions. To distinguish between the two clicks, we can check whether there is a _selected_ piece, since there's no way to move a piece if we don't know which piece to move.

To make the game more user intuitive, we also want to "highlight" the piece that's selected to move. To highlight a piece, we just change the background color of the piece's square to a brighter color.

```python
# gui.py

class BoardGui(tk.Frame):
  def __init__(self, ...):
    # ...
    self.selected_piece: tuple[Piece, BoardCoordinates] | None = None

  # ...

  def click(self, event: tk.Event):
    # Figure out which square we've clicked
    col_size = row_size = event.widget.master.square_size
    current_column = int(event.x / col_size)
    current_row = int(BOARD_SIZE - (event.y / row_size))

    position = BoardCoordinates(current_row, current_column)
    piece = self.chessboard.get_piece_at(position)

    # Move on second click
    if self.selected_piece:
      self.move(self.selected_piece[1], position)
      self.selected_piece = None
      self.highlighted = None
      # self.refresh()
      # self.draw_pieces()

    self.highlight(position)
    # self.refresh()
    if self.highlighted is not None:
      for square in self.highlighted:
        self.square_background(square, "spring green")
  # ...
```

Let's now move on to implementing the functions that this `click` function calls:
- `move`: this function just calls the relevant functions within `Board` to update the board's internal state
- `highlight`: this function specifies which squares should be highlighted, and also updates the `selected_piece`

```python
# gui.py

  def move(self, p1: BoardCoordinates, p2: BoardCoordinates):
    piece = self.chessboard.get_piece_at(p1)
    enemy = self.chessboard.get_opponent(piece.color)
    dest_piece = self.chessboard.get_piece_at(p2)

    if dest_piece is not None and dest_piece.color == piece.color:
      return

    self.chessboard.move(p1, p2)

  def highlight(self, pos: BoardCoordinates):
    piece = self.chessboard.get_piece_at(pos)
    if piece is None or (piece.color != self.chessboard.player_turn):
      return

    self.selected_piece = (piece, pos)
    self.highlighted = [pos]
```

**Following part depends on whether `refresh` is completed in Part 1**

We're now done with this part right? We're now able to read user mouse clicks and update the board based on the mouse click, that sounds pretty much done to me for this part. Well, try running the game and make a few moves and see if anything's wrong with the behaviour.

The chess pieces are being duplicated!

## Cleaning up the display

A more accurate description to what you're seeing is that the chess piece in its old location is not being removed. To remove the chess pieces that are already moved from its original position, we can actually just call a convenient function that we have defined in Part 1, `draw_pieces`. If you remember, this function draws all the pieces on the board based on its the `Board`'s state. On top of being used to draw the initial board, it can actually be used to update the board after every single move. This ensures that the board displayed to the player is consistent with the board that the game has.

So, we just have to call `draw_pieces` every time a piece is moved:

```python
gui.py

  def click(self, event: tk.Event):
    # ...

    # Move on second click
    if self.selected_piece:
      self.move(self.selected_piece[1], position)
      self.selected_piece = None
      self.highlighted = None
      self.refresh()
      self.draw_pieces()
    
    # ...
```

Try running the game again now! You should be able to play the chess game normally, as if you're playing on a physical chess board -- meaning you can move your piece anywhere you want on the board.

In the next part, we will get the game to enforce some chess rules, making sure only legal moves are permitted.

