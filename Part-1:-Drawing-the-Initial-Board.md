# Part 1: Drawing the Initial Board
> 🙋 Ask for help: Let us know if you run into any errors during installation and we'll try to help you out!

## 0. Downloading the Assets and Installing the Modules
### ✅ Task: Downloading the Assets
* Before we begin, we need to download some assets that we will be using for the project. The main assets that we will be downloading are the `.png` images of the chess pieces to be shown on the GUI
  * ![Uploading image.png…]()
* There are 2 ways that we can download the assets:
  1. Downloading the `.zip` file
  2. Using git

#### Downloading the `.zip` file
1. Go to [https://github.com/HackMelbourne/DecodED4-Chess](https://github.com/HackMelbourne/DecodED4-Chess)
2. Click on the blue `<> Code` button
  * ![image](https://github.com/HackMelbourne/DecodED4-Chess/assets/66938425/2a138497-3b60-4239-b411-f6586404d7fb)
3. Click on `Download ZIP`
  * ![image](https://github.com/HackMelbourne/DecodED4-Chess/assets/66938425/9df9c0a0-4a6d-4b2c-8fd7-d2edf06213ec)
4. Extract the `.zip` file using 

#### Using git
> 📝 NOTE: You don't have to do this if you've already downloaded the `.zip` file; this is just an alternative way to download the assets that is slightly more advanced.
> 📝 NOTE: Make sure you have [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
1. Go to [https://github.com/HackMelbourne/DecodED4-Chess](https://github.com/HackMelbourne/DecodED4-Chess)
2. Copy the HTTPS URL
3. Clone the repository
  * If you're using VS Code, you can do this by opening a new window, clicking on `Clone Git Repository...`, entering the HTTPS link and choosing the location of your project
  * Otherwise, `cd` into the location of your project and clone it entering the following into the terminal (replace `<HTTPS_URL_FROM STEP 2>` with the actual url):
    ```
    git clone <HTTPS_URL_FROM STEP 2>
    ```

### ✅ Task: Installing `Tkinter`
* [Tkinter](https://docs.python.org/3/library/tkinter.html) is a Python library used for creating graphical user interfaces (GUIs). It provides tools and widgets (like buttons, labels, text fields) that allow you to build windows and interactive elements for your programs.
* To install it, type this into your terminal:
  ```
  pip install tk
  ```

## Declaring the Pieces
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

## Board

## Tkinter basics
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


## Populate Tkinter Window with Chess Board
> 