In this page we will explain the Button class.
## Button
This class serves as pattern for creating all our buttons that show up in the program.

### Title
Every button has a string that is drawn on top of it, it is the text that displays.

### Size
Sets the button's size, 
we created a file called constants.py that keeps all the constants we used in the making of the GUI to allow for easy switch on demand.

### Color
Sets the button's color,
in our program we use 2 colors only, black for the button for its default, and the color turns to gray on hover.

### Rect
Sets the button's rect, necessary for detecting whether the mouse is on the button or not, for click detection.

### OnClick
Dictates what function will run whenever our mouse is clicked.

### IsVisible
Boolean that helps us show certain buttons only on certain occasions, for design purposes.

### Position
Sets the button's location, during runtime we set our 4 main buttons to be in the center of the screen, one after another.

### Methods
- render
Function that draws the button on the screen incase it's is_visible is set to True
- check
Function that checks if the user has put the mouse on top of the button and clicked it, if he did, the OnClick function is called.
- checkHover
Function that checks if the user's cursor is on top of the button and if it is, return True.
The rest of the functions are standard getters and setters.