# Interfaces for Elements

This document summarizes the key interfaces that define the behavior of various GUI elements in the `deus.guilib` library.

## IButton

The `IButton` interface extends the `IClickable` interface, adding toggle functionality and the ability to handle a disabled state. It includes the following methods:

- **`boolean isOn()`**: Checks if the button is currently in the "on" state.
- **`boolean isDisabled()`**: Checks if the button is disabled.
- **`IElement setToggleMode(boolean bool)`**: Sets the button to toggle mode.
- **`boolean isToggle()`**: Checks if the button is in toggle mode.
- **`void toggle(boolean activate)`**: Toggles the button state based on the provided activation status.

## IClickable

The `IClickable` interface defines methods for handling interactions with clickable GUI elements. Its methods include:

- **`void onPush()`**: Called when the element is pressed.
- **`void onPushOut()`**: Called when the mouse is released outside the element after being pressed.
- **`void onRelease()`**: Called when the element is released after being pressed.
- **`void whilePressed()`**: Called continuously while the element is being pressed.
- **`boolean isHovered()`**: Checks if the mouse is hovering over the element.
- **`void update(int mouseX, int mouseY)`**: Updates the element's state based on the current mouse coordinates.

## IUpdatable

The `IUpdatable` interface is for elements that require periodic updates to their state. It includes:

- **`void update()`**: Updates the state of the element, typically to refresh or recalculate its internal state.

These interfaces provide a structured way to implement interactive and dynamic GUI elements in the library.
