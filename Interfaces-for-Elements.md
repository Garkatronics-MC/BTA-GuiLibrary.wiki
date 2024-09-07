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

---

# IButton Interface

The `IButton` interface extends the `IClickable` interface, adding button-specific functionality such as toggling states and handling enabled/disabled states.

## Methods

### Button State
- **`boolean isOn()`**  
  Checks if the button is currently in the "on" state (if applicable).

- **`boolean isDisabled()`**  
  Checks if the button is disabled.

### Toggle Mode
- **`IElement setToggleMode(boolean bool)`**  
  Enables or disables toggle mode for the button.

- **`boolean isToggle()`**  
  Checks if the button is in toggle mode.

- **`void toggle(boolean activate)`**  
  Toggles the button state on or off based on the given boolean.

---

# ILambda Interface

The `ILambda` interface is a functional interface designed for executing an action on an `IElement`. It can be used to define custom behavior for elements in the GUI.

## Methods

- **`void execute(IElement element)`**  
  Executes an action on the given `IElement`.

