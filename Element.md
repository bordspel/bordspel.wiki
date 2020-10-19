# Element

The `Element` Class in an Abstract Class which can be inherited to create new objects.

### Initiation
`__init__(id)`
* id\
Used to identify the `Element`

### Basic Usage
`#getID()`\
Returns the ID which got passed to the `Element` at creation. Used to identify `Elements`.

`#isHidden()`\
Returns if the `Element` is hidden.

`#hide()`\
Makes the `Element` invisible.

`#show()`\
Makes the `Element` visible.

`#remove()`\
Removes the `Element` from it's `Layer`.\
Note: This might behave weird when the `Element` gets added to multiple `Layers`

### Listeners
`#mouseFunction(callback)`\
Adds the callback function to the list of functions which get called at `mouseClicked(), mouseMoved(), mousePressed() and mouseReleased()`

`#removeMouseFunction(callback)`\
Removes the callback function from the list of functions which get called at `mouseClicked(), mouseMoved(), mousePressed() and mouseReleased()`

`#drawFunction(callback)`\
Adds the callback function to the list of functions which get called at `draw()`

`#removeDrawFunction(callback)`\
Removes the callback function from the list of functions which get called at `draw()`

`#keyFunction(callback)`\
Adds the callback function to the list of functions which get called at `keyTyped()`

`#removeKeyFunction(callback)`\
Removes the callback function from the list of functions which get called at `keyTyped()`