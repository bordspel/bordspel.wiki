# Element

The `Element` Class in an Abstract Class which is used to draw, listen for keys or listen for mouse.

### Initiation
`layer.createElement(ID, x, y)`
* id\
Used to identify the `Element`
* x\
x coordinate of the `element`.
* y\
y coordinate of the `Element`.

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
`#registerMouseListener(callback)`\
Adds the callback function to the list of functions which get called at `mouseClicked(), mouseMoved(), mousePressed() and mouseReleased()`

`#unregisterMouseListener(callback)`\
Removes the callback function from the list of functions which get called at `mouseClicked(), mouseMoved(), mousePressed() and mouseReleased()`

`#registerDrawFunction(callback)`\
Adds the callback function to the list of functions which get called at `draw()`

`#unregisterDrawFunction(callback)`\
Removes the callback function from the list of functions which get called at `draw()`

`#registerKeyFunction(callback)`\
Adds the callback function to the list of functions which get called at `keyTyped()`

`#unregisterKeyFunction(callback)`\
Removes the callback function from the list of functions which get called at `keyTyped()`