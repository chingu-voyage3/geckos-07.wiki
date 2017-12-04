# state.currentLevel (Status: In Development)
Stores information for the current level that the player is on. This information includes rows, boxWidth, and boxHeight. This information is gathered by calling `App.getLevelRows()`.
## Rows
Stores map-related information for the current level in the form of startX: int, startY: int, endX: int.
### state.currentLevel.rows.startX
The X position that is the start of the given block element.
### state.currentLevel.rows.startY
The y position that is the start of the given block element.
### state.currentLevel.rows.endX
The x position that is the end of a given block element.
## boxWidth
The width of the given block element.
## boxHeight
The height of the given block element. 