Welcome to the Tetris wiki!

## Classes discription
### Cell
Call represent one cell on field
it has two states enable/disable
and color
### GameController
it's a composition of:

`GameTimer timer;`

`GameField field;`

`Tetramino tetramino;`

`VisualRepresent represent;`

realize `onGameTimer()`
which is called by `timer` and upate game state

### GameField
represent matrix of cells
and some methods to manipulate with matrix
### GameTimer
just call `onGameTimer()` sometime
### Tetramino
Represent tetramino.
It has position 'pos', array of four relative positions 'parts',
which defile the "config" of tetramino
also it has methods to move and rotate self
### VisualRepresent
it takes data from field and display representation of it