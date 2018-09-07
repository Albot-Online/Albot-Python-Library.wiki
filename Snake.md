
## Content
* [Game Rules](#Snake-Game-Rules)
* [Connecting](#Snake-Connecting)
* [Getting Updates](#Snake-Getting-Updates)
* [Game Board](#Snake-Game-Board)
* [Game Over](#Snake-Game-Over)
* [Making Moves](#Snake-Making-Moves)
* [Getting Possible Moves](#Snake-Getting-Possible-Moves)
* [Simulating Moves](#Snake-Simulating-Moves)
* [Evaluating Boards](#Snake-Evaluating-Boards)
* [Restarting](#Snake-Restarting)
<br>

## Game Rules <a name="Snake-Game-Rules"> </a>
For information about the game, controlls and its rules see the [official documentation](https://www.albot.online/snake/).
<br>
<br><br>

## Connecting <a name="Snake-Connecting"> </a>
To connect to Albot.Online simply create an instance of the **SnakeGame** class. When doing so you can specify to what port and IP. Usually the standard values of '127.0.0.1' and 4000 is good.
```python
game = SnakeGame(Ip='127.0.0.1', Port=4000)
```
<br><br>

## Getting Updates <a name="Snake-Getting-Updates"> </a>
Snake is a form of realtime game, for more information how this is handled by Albot.Online see [Realtime Games](https://www.albot.online/the-basics/).

Whenever you wish to retrieve the latest state of the game you use the **game.waitForNextGameState()**. This is a blocking call, so it will block your current thread until a new update is available. After this, the current board will be available via the public variable **game.currentBoard**.
```python
game.waitForNextGameState()
board = game.currentBoard
```
<br><br>

## Game Board <a name="Snake-Game-Board"> </a>
When you use get retrieve a new state using the library, it comes in the form of a **SnakeBoard**. This class has some attributes and functionality that you can make use of.
### Grid
A 10x10 matrix in the form of a nested list representing the board, where every cell is in one of the four states:<br> _(**'P'** = Player, **'E'** = Enemy, **'X'** = Blocked, **'0'** = Empty)_
The indexing follows standard matrix notation:
```python
self.grid[y][x]
```
### Players
Both ***player*** and ***enemy*** can be accessed directly, both having the three properties:
_(**'dir'** = currentDirection, **'x'** = X-Position, **'y'** = Y-Position)_
```python
p = board.player
if(board.grid[p.y][p.x+1] == '0' and p.dir != 'left'): #Go right if the right cell is empty and it's reachable
    game.moveRight()
```
### Blocked list
In addition to the normal grid there also exists a list containing all the blocked positions. Where every position is stored in the form of a dictionary as such:
```python
print(board.blocked[3])
```
Example Output:
```python
{'x': 2, 'y': 2}
```
### Print Board
Prints a visual representation of the current board to the console. If you wish you can specify a name for the printed board.
```python
board.printBoard("My current board")
```
Example Output: 
```python
* * * * *My current board* * * * * *
X X X 0 0 0 0 0 0 0
X 0 X X 0 0 0 0 0 0
X X X X 0 0 0 0 0 0
0 0 X X 0 0 0 0 0 0
E X X X 0 0 0 0 0 0
0 X 0 P 0 0 0 0 0 0
0 X 0 0 0 X X X 0 0
0 X 0 0 X X 0 X 0 0
0 X X X X 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
* * * * * * * * * * *
```
<br><br>

## Game Over <a name="Snake-Game-Over"> </a>
The board state is returned when calling **game.waitForNextGameState()**, this is effective when checking for game over in the game loop! When the game ends, the board state received is going to be "playerWon", "enemyWon" or "draw". Here is a convenient way of getting the new state and checking for game over:
```python
while(game.waitForNextGameState() == "ongoing"):
    playGame()
```
You can also get the board state later via the public variable **game.boardState**. 
<br><br>

## Making moves <a name="Snake-Making-Moves"> </a>
When sending your moves to the client you have some choices. Mainly the difference is in how you wish to input what type of move you are making.
### Game.makeMove
Takes a string as input (**'left'**, **'right'**, **'up'** or **'down'**) 
```python
game.makeMove('left')
```
### Game.makeMoveInt
Takes a int as input (**0 = 'right'**, **1 = 'up'**, **2 = 'left'** or **3 = 'down'**)
```python
game.makeMoveInt(3) #Moves down 
```
### Direct moves
There also exists direct functions for every direction
```python
game.makeMoveLeft()
game.makeMoveRight()
game.makeMoveUp()
game.makeMoveDown()
```
<br><br>

## Getting Possible Moves <a name="Snake-Getting-Possible-Moves"> </a>
To get the available moves at a specific state you can use the **SnakeGame.getPossibleMoves(board)**. You input a **SnakeBoard**, and will get two lists containing the available moves for **player** and **enemy**.
```python
playerMoves, enemyMoves = game.getPossibleMoves(board)
print(playerMoves, enemyMoves)
```
Example Output:
```python
['left', 'up', 'right']
['down', 'right', 'up']
```
<br><br>

## Simulating Moves <a name="Snake-Simulating-Moves"> </a>
To simulate a theoretical move you can make use of the **SnakeGame.simulateMove(board, playerDir, enemyDir)** that returns a new theoretical board.
```python
board.printBoard("Original board")
simBoard = game.simulateMove(board, 'right', 'down')
simBoard.printBoard("Simulated board")
```
Example output:
```python
* * * * *Original board* * * * * *
X X X 0 0 0 0 0 0 0
X 0 X X 0 0 0 0 0 0
X X X X 0 0 0 0 0 0
0 0 X X 0 0 0 0 0 0
E X X X 0 0 0 0 0 0
0 X 0 P 0 0 0 0 0 0
0 X 0 0 0 X X X 0 0
0 X 0 0 X X 0 X 0 0
0 X X X X 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
* * * * * * * * * * *
* * * * *Simulated board* * * * * *
X X X 0 0 0 0 0 0 0
X 0 X X 0 0 0 0 0 0
X X X X 0 0 0 0 0 0
0 0 X X 0 0 0 0 0 0
X X X X 0 0 0 0 0 0
E X 0 X P 0 0 0 0 0
0 X 0 0 0 X X X 0 0
0 X 0 0 X X 0 X 0 0
0 X X X X 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
* * * * * * * * * * *
```
<br><br>

## Evaluating Boards <a name="Snake-Evaluating-Boards"> </a>
To get the current state of a board you can use the function **SnakeGame.evaluateBoard(board)**, that returns a string explaining state of the inputted board: (**'ongoing'**, **'draw'**, **'playerWon'** or **'enemyWon'**)
```python
print(game.evaluateBoard(board))
```
Example output:
```python
playerWon
```
<br><br>

## Restarting <a name="Snake-Restarting"> </a>
To have your bot automatically restart the game you can make use of the function **SnakeGame.RestartGame()**