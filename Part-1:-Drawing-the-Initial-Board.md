# Part 1: Drawing the Initial Board
> 🙋 Ask for help: Let us know if you run into any errors during installation and we'll try to help you out!

## 0. Downloading the Assets and Installing the Modules
### ✅ Task: Downloading the Assets
* Before we begin, we need to download some assets that we will be using for the project. The main assets that we will be downloading are the `.png` images of the chess pieces to be shown on the GUI
* There are 2 ways that we can download the assets:
  1. Downloading the `.zip` file
  2. Using git

#### Downloading the `.zip` file
1. Go to [https://github.com/HackMelbourne/DecodED4-Chess](https://github.com/HackMelbourne/DecodED4-Chess)
2. Click on `Download ZIP`
  * ![Screenshot 2023-09-02 at 9 51 00 am](https://github.com/HackMelbourne/DecodED4-Chess/assets/77240633/c2e7ee8e-2965-4fb7-a463-99dfdd523dd5)

3. Extract the `.zip` file 

#### Using git
> 📝 NOTE: You don't have to do this if you've already downloaded the `.zip` file; this is just an alternative way to download the assets that is slightly more advanced.
> 📝 NOTE: Make sure you have [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
1. Go to [https://github.com/HackMelbourne/DecodED4-Chess](https://github.com/HackMelbourne/DecodED4-Chess)
2. Click on "Use this template" and "Create a new repository"
3. Create the repository on your own account
4. Clone the repository
  * If you're using VS Code, you can do this by opening a new window, clicking on `Clone Git Repository...`, entering the HTTPS link and choosing the location of your project
  * Otherwise, `cd` into the location of your project and clone it entering the following into the terminal (replace `<HTTPS_URL>` with the actual url of _your_ repository):
    ```
    git clone <HTTPS_URL>
    ```

### ✅ Task: Installing `Tkinter`
* [Tkinter](https://docs.python.org/3/library/tkinter.html) is a Python library used for creating graphical user interfaces (GUIs). It provides tools and widgets (like buttons, labels, text fields) that allow you to build windows and interactive elements for your programs.
* To install it, type this into your terminal:
  ```
  pip install tk
  ```

### ✅ Task: Installing `Pillow`
* [Pillow](https://pillow.readthedocs.io/en/stable/) adds image processing capabilities to your Python interpreter. It provides extensive file format support, an efficient internal representation, and fairly powerful image processing capabilities.
* To install it, type this into your terminal:
  ```
  pip install Pillow
  ```

## 1. Project Structure

Since this is a decently big program, we need to split the code into multiple files so that our files won't get too large. The entrypoint to our project can be called `chess.py`, and we can define all game logic implementation within a `chesslib` folder.

Here's how our project directory would look like:

```py
chess_project/
├─ chesslib/
│  ├─ __init__.py
│  ├─ piece.py
│  ├─ board.py
│  ├─ ...
├─ img/
├─ chess.py
```

Of all these files, the only file you need to create right now is `__init__.py`. You don't need to do anything in there, the file just needs to exist. This is so that we can import code from the files in `chesslib`.

## 2. Declaring the Pieces
![image](https://github.com/HackMelbourne/DecodED4-Chess/assets/66938425/2a0389a2-c746-4f1d-bcf4-0b6a41f9261e)

1. Create a `pieces.py` file
2. The `Piece` class
  ```py
  class Piece:
    def __init__(self, color):
        self.color = color
        self.abbreviation = ""

    def __str__(self):
        return self.abbreviation

    def possible_moves(self):
        """TODO: Find all possible moves for a piece"""
        pass

    def place(self, board):
        """TODO: Place piece within a board"""
        pass
  ```
3. The `Pawn` class
  ```py
  class Pawn(Piece):
    def __init__(self, color):
        Piece.__init__(self, color)
        self.abbreviation = "P"
  ```
4. Exercise: Create all the other pieces
  * Now it's your turn, try creating a class for all of the other pieces. Here's a list of pieces to help you out:
    * Pawn (P)
    * Knight (N)
    * Rook (R)
    * Bishop (B)
    * Queen (Q)
    * King (K)

## 3. Board

We also need to place the `Piece` objects onto the board, so we will create a `Board` class to store each piece. We will define this class within a new file called `board.py`.

```py
# board.py

class Board:
  # ...
```

We need some way to store where a specific `Piece` is on the board, i.e. its location. We can treat the chess board as an 2 dimensional grid, with an x and y axis. So, the location of a piece can be represented by a pair of x, y coordinates. Since we might want to perform different operations to a piece's coordinates in the future (and in fact we will), I will define a new class, `BoardCoordinates` to store these 2 variables. Also, having a class that stores a pair of x, y coordinates also makes it easier to keep track of them, since we can treat the coordinates as 1 variable, instead of 2 separate variables. We can store this class in a separate file called `utils.py`, which stores the miscellaneous stuffs that are used in multiple places.

```py
# utils.py

class BoardCoordinates:
    def __init__(self, row: int, col: int):
        self.row = int(row)
        self.col = int(col)
```

Now that we have a mechanism to represent the location on a board, we still need to define a data structure to store where each piece is. We can use a dictionary to achieve this, with the key as a location and the value as the piece on that location. Since no two piece can be on the same location on a chess board, a dictionary would be perfect for this situation. However, a dictionary cannot use a `class` as they key, so we will need a way to convert the key to a string. Fortunately, since we have conveniently used a class to represent the coordinates, we can just add a function to the class that returns a string representation of coordinates. 

Since we are converting our coordinates to string anyways, let's convert the coordinates to the [chess algebraic notation](https://www.chess.com/terms/chess-notation).

```py
# utils.py

Y_AXIS_LABEL = ('A', 'B', 'C', 'D', 'E', 'F', 'G', 'H')
X_AXIS_LABEL = tuple(range(1, 9))

class BoardCoordinates:
    # ...

    # Convenient function that automatically converts the object to its string format when needed
    def __str__(self):
        return self.letter_notation().upper()

    def letter_notation(self):
        if not self.is_in_bounds():
            return
        return Y_AXIS_LABEL[int(self.row)] + str(X_AXIS_LABEL[int(self.col)])
```

Let's now create the board class. To generate the initial board, we need a way to store what the initial board is like so that our program can easily understand and place the pieces at the appropriate place. Fortunately, the chess community has come up with a very convenient notation, called the [FEN Notation](https://www.chess.com/terms/fen-chess). Basically, it uses characters to represent the entire chess board, and different characters represent different pieces, telling us where each piece is supposed to be placed at (as well as some additional data).

```py
# board.py
import re

from .utils import BoardCoordinates

# FEN notation for the initial board state
INIT_FEN = "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1"

class Board:
    def __init__(self):
        self.positions = [None]
        self.state = {}    # internal state of the board: dict[str, Piece]
        self.player_turn = "white"
        self.load(INIT_FEN)

    def load(self, config):
        """Import state from FEN notation"""
        fen = config.split(" ")
        fen[0] = re.compile(r"\d").sub(expand_blanks, fen[0])
        self.positions = [None]
        for x, row in enumerate(self._get_rows(fen[0])):
            for y, letter in enumerate(row):
                if self._is_cell_empty(letter):
                    continue
                coords = BoardCoordinates(7 - x, y)
                letter_coords = coords.letter_notation()
                self.state[letter_coords] = generate_piece(letter)
                self.state[letter_coords].place(self)

        if fen[1] == "w":
            self.player_turn = "white"
        else:
            self.player_turn = "black"
```

Oops! there are some red squiggly lines in our code, meaning that we have not implemented some functions. Let's tackle some of the simpler ones first: `expand_blanks`, `_get_rows` and `_is_cell_empty`. These 3 functions are helper functions to help us interpret the FEN notation:

```py
# board.py

def expand_blanks(match):
    return " " * int(match.group(0))

class Board:
    # ...
    def _get_rows(self, fen):
        return fen.split("/")

    def _is_cell_empty(self, val):
        return val == " "
```

You'll also notice that we currently do not have a `generate_piece` function, so let's create that now. The generate piece method takes in the abbreviated form of a piece (as defined in the FEN notation, as well as in our piece classes), and returns a new instance of that piece, as an object. In FEN notation, an uppercase letter denotes that the piece is "white", otherwise the piece is "black".

```py
# pieces.py

def generate_piece(letter):
    if letter in (None, " ") or len(letter) > 1:
        return

    if letter.isupper():
        color = "white"
    else:
        color = "black"

    piece = letter.upper()
    if piece == "P":
        return Pawn(color)
    if piece == "R":
        return Rook(color)
    if piece == "N":
        return Knight(color)
    if piece == "B":
        return Bishop(color)
    if piece == "Q":
        return Queen(color)
    if piece == "K":
        return King(color)
```

Remember to import this function into `board.py` to use it.

Finally, since we know that when drawing the chessboard we would need **all** of the locations and their respective pieces in the board class (which is stored in `self.state`), we can create a function that makes it easy to fetch the entire board state (also known as a "getter"):

```py
# board.py

class Board:
    def items(self):
        return self.state.items()
```

Recall that if you call `items` on a dictionary, it returns a list of key-value pairs so that we can easily iterate through it.

We can now move on to drawing the game board graphically on a window.

### Tkinter basics

Here is a brief introduction to Tkinter, the graphical user interface (GUI) library that we will be using. 

Note: This workshop will not go into the details for each individual functions for the graphical user interface (GUI), Tkinter. We will briefly describe what the functions we are using do, but if you want to learn more about it you should check out their [Official documentation](https://docs.python.org/3/library/tkinter.html).


* Empty Window
  ```py
  import tkinter as tk

  window = tk.Tk()
  # Code to add widgets will go here...
  window.mainloop()
  ```
  ![image](https://github.com/HackMelbourne/DecodED4-Chess/assets/66938425/d2177e60-0e25-48aa-ae41-6da2f9dc6ab8)

* Widgets
  ```
  import tkinter as tk

  window = tk.Tk()

  # Customising the window's title and size
  window.title("Hello world")
  window.geometry("300x300")
  
  # Adding a Text Widget
  hello = tk.Label(text="Hello world!")
  hello.pack()

  # Adding a Button Widget
  button = tk.Button(text="Click me!")
  button.pack()

  tk.mainloop()
  ```
  ![image](https://github.com/HackMelbourne/DecodED4-Chess/assets/66938425/4d5756f5-6327-4447-bd80-247c658e899c)

### Drawing and Populating Board with Pieces

We will define our GUI code in a file called `gui.py` within `chesslib`, and let's start with importing the libraries that we will need for our GUI:

```py
# gui.py

import tkinter as tk
from PIL import ImageTk, Image
```

Then, let's define a class that holds all our logic for putting things in their correct position in the GUI.

```py
# gui.py

class BoardGui(tk.Frame):
    def __init__(self, parent, chessboard, square_size=64):
        super().__init__()
        self.pieces = {}
        self.icons  = {}    # To store the images for each piece
        self.rows = 8
        self.columns = 8
        self.chessboard = chessboard
        self.square_size = square_size  # size of each square in the chess board

        canvas_width = self.columns * square_size
        canvas_height = self.rows * square_size

        tk.Frame.__init__(self, parent)

        self.canvas = tk.Canvas(self, width=canvas_width, height=canvas_height, background="grey")
        self.canvas.pack(side="top", fill="both", anchor="c", expand=True)
```

Then, we will also need a function to actually "create" this class and start the `mainloop` (as shown before):

```py
# gui.py

# ...

def display(chessboard: Board):
    root: tk.Tk = tk.Tk()
    root.title("Python Chess")

    gui = BoardGui(root, chessboard)
    gui.pack(side="top", fill="both", expand=True, padx=4, pady=4)
    gui.draw_pieces()

    root.mainloop()
```

From this function, you can probably guess that the `draw_pieces` function is the function that actually "draws" each chess piece on the board -- hence its name. So let's implement that now.

```py
class BoardGui(tk.Frame):
    # ...
    def draw_pieces(self):
        self.canvas.delete("piece")   # clear all existing pieces on the canvas to prevent duplicates

        for coord, piece in self.chessboard.items():
            if piece is not None:
                coordinates = letter_to_board_coords(coords)
                self.draw_piece(piece, coordinates.row, coordinates.col)
```

This function is pretty straightforward: for every piece in the board, we `draw` the piece in its location. 

Since (if you can remember) the coordinates are stored as strings in the board's `state`, we need a way to convert the string coordinates back to a `BoardCoordinates` object. That's what the `letter_to_board_coords` function does:

```py
# utils.py

def letter_to_board_coords(coord):
    return BoardCoordinates(Y_AXIS_LABEL.index(coord[0]), int(coord[1]) - 1)
```

Then, we have another helper function to help us in drawing a singular piece in the provided row and column:

```py
# gui.py
class BoardGui():
    # ...

    def draw_piece(self, piece, row, col):
        """Draw a piece on the board"""
        x = col * self.square_size
        y = (7-row) * self.square_size
        image_filename = f"img/{piece.color}{piece.abbreviation.lower()}.png"
        piece_name = f"{piece.abbreviation}{x}{y}"

        if image_filename not in self.icons:
            self.icons[image_filename] = ImageTk.PhotoImage(file=image_filename, width=32, height=32)

        self.add_piece(piece_name, self.icons[image_filename], row, col)

    def add_piece(self, name, image, row=0, col=0):
        """Place an image on the board"""
        x = (col + .5) * self.square_size
        y = (7 - (row - .5)) * self.square_size

        self.canvas.create_image(x, y, image=image, tags=(name, "piece"), anchor="c")
        self.place_piece(name, row, col)

    def place_piece(self, name, row, col):
        """Place a piece at the given row/column"""
        self.pieces[name] = (row, col)
        x = (col * self.square_size) + int(self.square_size / 2)
        y = ((7 - row) * self.square_size) + int(self.square_size / 2)
        self.canvas.coords(name, x, y)
```

Recall that we had a line `self.canvas.delete("piece")` before, the reason this line knows which specific images to remove is through the image's tag, and we have given every piece a `"piece"` tag.

### Setting the background colours

Traditionally, a chessboard has a "checkered" background

<img width="465" alt="Screenshot 2023-08-27 at 2 13 49 pm" src="https://github.com/HackMelbourne/DecodED4-Chess/assets/77240633/c95297c6-ef25-4004-93b2-c25603b11fce">

We can have this pattern in our chess game as well. To do this, we can create a function that does just this:

```py
# board.py

class BoardGui:
    # ...
    def square_background(self, coord, color=None):
        """Change the color of the square at `coord` to `color`"""
        if color is None:
            color = get_color_from_coords(coord)
        x1 = (coord.col * self.square_size)
        y1 = ((7 - coord.row) * self.square_size)
        x2 = x1 + self.square_size
        y2 = y1 + self.square_size

        # Draw a rectangle with the given colour
        self.canvas.create_rectangle(x1, y1, x2, y2, outline="black", fill=color, tags="square")

        # see if we need to redraw a piece
        piece = self.chessboard.get_piece_at(coord)
        if piece is not None:
            self.draw_piece(piece, coord.row, coord.col)
```

We want to call this function every time something changes in the board, because the piece and its background needs to be redrawn together. So, let's define a function that's called every time something changes in the game. This function will also be responsible for defining the individual background colours for each square because as you might notice, our previous function doesn't actually define an exact colour for a square.

```py
# board.py

class BoardGui:
    # ...
    def refresh(self):
        """Redraw the board"""
        self.canvas.delete("square")
        
        # Alternating colours
        color = self.color2
        for row in range(self.rows):
            if color == self.color2:
                color = self.color1
            else:
                color = self.color2

            for col in range(self.columns):
                if self.highlighted is not None and BoardCoordinates(row, col) in self.highlighted:
                    self.square_background(BoardCoordinates(row, col), 'spring green')
                else:
                    self.square_background(BoardCoordinates(row, col), color)
                color = self.color1 if color == self.color2 else self.color2
        for name in self.pieces:
            self.place_piece(name, self.pieces[name][0], self.pieces[name][1])
        self.canvas.tag_raise("piece")
        self.canvas.tag_lower("square")
```

Note that you will need to define the two colours that you want your chess board to have. You can define it in the `__init__()` function of the `BoardGui` class:

```py
def __init__():
    # ...
    self.color1 = "white"
    self.color2 = "grey"
```

To configure it so that the `refresh` function is called when it's needed to, you will need to add the following line to the same `__init__()` function as before:

```py
def __init__():
    # ...
    self.canvas.bind("<Configure>", self.refresh)
```

### Additional Functions

Here are some additional functions that need to be implemented:

```
def get_color_from_coords(coords: BoardCoordinates):
    return [COLOR_1, COLOR_2][(coords.row - coords.col) % 2]

class BoardCoordinates:
    # ....
    def is_in_bounds(self):
        if self.col < 0 or self.col >= BOARD_SIZE or \
                self.row < 0 or self.row >= BOARD_SIZE:
            return False
        else:
            return True
```

## Game Entrypoint

You might now wonder: "How do I run my program?" Well, that's a good question because we currently don't exactly have a way to run our program. So let's do that now.

We can create a `chess.py` file in the root of the project:

```py
# chess.py

from chesslib.gui import display
from chesslib.board import Board

game = Board()

display(game)
```

Now, try to run this file and you will (hopefully) see a chessboard displayed!

```bash
python3 chess.py
```