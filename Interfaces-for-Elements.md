# IClickable Interface

The `IClickable` interface defines the behavior for clickable GUI elements, providing methods to handle interactions like pressing, releasing, and hovering.

## Methods

### Interaction
- **`void onPush()`**  
  Called when the element is pressed.

- **`void onPushOut()`**  
  Called when the mouse is released outside the element after a press.

- **`void onRelease()`**  
  Called when the element is released after being pressed.

- **`void whilePressed()`**  
  Called repeatedly while the element is being pressed.

### Hover State
- **`boolean isHovered()`**  
  Checks if the mouse is hovering over the element.

### Update
- **`void update(int mouseX, int mouseY)`**  
  Updates the element's state based on the current mouse coordinates.

---

# IUpdatable Interface

The `IUpdatable` interface defines a method for updating the state of an element.

## Methods

- **`void update()`**  
  Updates the element's state. This method is typically called to refresh or recalculate the element's internal state.
