
## Content
* [Game Rules](#Conn4-Game-Rules)
* [Connecting](#Conn4-Connecting)
* [Getting Updates](#Conn4-Getting-Updates)
* [Game Board](#Conn4-Game-Board)
* [Game Over](#Conn4-Game-Over)
* [Making Moves](#Conn4-Making-Moves)
* [Getting Possible Moves](#Conn4-Getting-Possible-Moves)
* [Simulating Moves](#Conn4-Simulating-Moves)
* [Evaluating Boards](#Conn4-Evaluating-Boards)
* [Restarting](#Conn4-Restarting)
<br>

## Game Rules <a name="Conn4-Game-Rules"> </a>
For information about the game, controlls and its rules see the [official documentation](https://www.albot.online/connect4/).
<br>
<br><br>

## Connecting <a name="Conn4-Connecting"> </a>
To connect to Albot.Online simply create an instance of the **Connect4Game** class. When doing so you can specify to what port and IP. Usually the standard values of '127.0.0.1' and 4000 is good.
```python
game = Connect4Game(Ip='127.0.0.1', Port=4000)
```
<br><br>

## Getting Updates <a name="Conn4-Getting-Updates"> </a>
Connect4 is a turn based game, for more information how this is handled by Albot.Online see [Turn Based Games](https://www.albot.online/the-basics/).

Whenever you wish to retrieve the latest state of the game you use the **game.waitForNextGameState()**. This is a blocking call, so it will block your current thread until a new update is available. After this, the current board will be available via the public variable **game.currentBoard**.
```python
game.waitForNextGameState()
board = game.currentBoard
```
<br><br>

## Game Board <a name="Conn4-Game-Board"> </a>
When you use get retrieve a new state using the library, it comes in the form of a **Connect4Board**. This class has some attributes and functionality that you can make use of.
### Grid
A 7x6 matrix in the form of a nested list representing the board, where every cell is in one of the three states:<br> _(**'1'** = Player, **'-1'** = Opponent or **'0'** = Empty)_
The indexing follows standard matrix notation:
```python
self.grid[y][x]
```
### Print Board
Prints a visual representation of the current board to the console. If you wish you can specify a name for the printed board.
```python
board.printBoard("My current board")
```
Example Output: 
```python
* * * * *My current board* * * * * *
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
* * * * * * * * * * *
```
<br><br>

## Game Over <a name="Conn4-Game-Over"> </a>
The board state is returned when calling **game.waitForNextGameState()**, this is effective when checking for game over in the game loop! When the game ends, the board state received is going to be "playerWon", "enemyWon" or "draw". Here is a convenient way of getting the new state and checking for game over:
```python
while(game.waitForNextGameState() == "ongoing"):
    playGame()
```
You can also get the board state later via the public variable **game.boardState**. 
<br><br>

## Making moves <a name="Conn4-Making-Moves"> </a>
When sending your moves to the client you call the function **Connect4Game.makeMove(int)** that takes an int 0-6, representing in what column you wish to drop.
```python
game.makeMove(3) # Drops the piece in the middle column 
```
<br><br>

## Getting Possible Moves <a name="Conn4-Getting-Possible-Moves"> </a>
To get the available moves at a specific state you can use the **Connect4.getPossibleMoves(board)**. You input a **Connect4Board**, and will get back a lists containing the available moves.
```python
possibleMoves = game.getPossibleMoves(board)
print(possibleMoves)
```
Example Output:
```python
['0', '1', '4', '6',]
```
<br><br>

## Simulating Moves <a name="Conn4-Simulating-Moves"> </a>
To simulate a theoretical move you can make use of the **Connect4.simulateMove(board, move, player)** that returns a new theoretical board. 
board = **Connect4Board** <br>
move = int _(**0-6**)_ <br>
player either **1** or **-1**
```python
board.printBoard("Original board")
simBoard = game.simulateMove(board, 3, 1)
simBoard.printBoard("Simulated board")
```
Example output:
```python
* * * * *Original board* * * * * *
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
* * * * * * * * * * *
* * * * *Simulated board* * * * * *
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 0 0 1 0 0 0
* * * * * * * * * * *
```
<br><br>

## Evaluating Boards <a name="Conn4-Evaluating-Boards"> </a>
To get the current state of a board you can use the function **Connect4Game.evaluateBoard(board)**, that returns a string explaining state of the inputted board: (**'ongoing'**, **'draw'**, **'playerWon'** or **'enemyWon'**)
```python
print(game.evaluateBoard(board))
```
Example output:
```python
playerWon
```
<br><br>

## Restarting <a name="Conn4-Restarting"> </a>
To have your bot automatically restart the game you can make use of the function **Connect4Game.RestartGame()**