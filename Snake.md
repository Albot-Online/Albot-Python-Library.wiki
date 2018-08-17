## Game Rules
For information about the game itself see the [official documentation](https://www.albot.online/snake/).

## Content
* Connecting
* Getting Updates
* Game Board
* Game Over
* Making Moves
* Getting Available Moves
* Simulating Moves
* Evaluating States
* Restarting


## Connecting
To connect to Albot.Online simply create an instance of the **SnakeGame **class. When doing so you can specify to what port and IP. Usually the standard values of '127.0.0.1' and 4000 is good.
```python
game = SnakeGame(Ip='127.0.0.1', Port=4000)
```

## Getting Updates
Snake is a form of realtime game, for more information how this is handled by Albot.Online see [Realtime Games](https://www.albot.online/the-basics/).

Whenever you wish to retreive the latest state of the game you use the SnakeGame.getNextBoard(). This is a blocking call, so it will block your current thread until a new update is available.
```python
board = game.getNextBoard()
```

## Game Board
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