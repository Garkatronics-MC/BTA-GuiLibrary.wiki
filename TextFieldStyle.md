The **TextFieldStyle** class is a configuration class designed to manage the appearance and behavior of text fields within the GUI. It provides settings for colors, background drawing, and cursor properties, allowing developers to customize the look and feel of text input elements.

## Description

The **TextFieldStyle** class encapsulates various stylistic attributes for text fields, including colors for different states (focused and default), background visibility, cursor blink interval, and the character used to represent the cursor. This class is essential for ensuring that text fields are visually appealing and user-friendly.

## Features

- **Customizable Colors**: Set different colors for background, text, and borders for focused and default states.
- **Background Control**: Option to draw or not draw the background for the text field.
- **Cursor Configuration**: Customize the cursor's blink interval and appearance.

## Main Methods

### Creation

- **`static TextFieldStyle create()`**: Creates and returns a new instance of **TextFieldStyle**.

### Getters

- **`int getFocusBackgroundColor()`**: Retrieves the background color when the text field is focused.
- **`int getFocusTextColor()`**: Retrieves the text color when the text field is focused.
- **`int getFocusBorderColor()`**: Retrieves the border color when the text field is focused.
- **`int getDefaultBackgroundColor()`**: Retrieves the default background color of the text field.
- **`int getDefaultTextColor()`**: Retrieves the default text color of the text field.
- **`int getDefaultBorderColor()`**: Retrieves the default border color of the text field.
- **`boolean isDrawBackground()`**: Checks if the background should be drawn.
- **`int getCursorBlinkInterval()`**: Retrieves the cursor blink interval in milliseconds.
- **`String getCursorCharacter()`**: Retrieves the character used to represent the cursor.

### Setters

- **`TextFieldStyle setFocusBackgroundColor(int focusBackgroundColor)`**: Sets the background color when the text field is focused.
- **`TextFieldStyle setFocusTextColor(int focusTextColor)`**: Sets the text color when the text field is focused.
- **`TextFieldStyle setFocusBorderColor(int focusBorderColor)`**: Sets the border color when the text field is focused.
- **`TextFieldStyle setDefaultBackgroundColor(int defaultBackgroundColor)`**: Sets the default background color of the text field.
- **`TextFieldStyle setDefaultTextColor(int defaultTextColor)`**: Sets the default text color of the text field.
- **`TextFieldStyle setDefaultBorderColor(int defaultBorderColor)`**: Sets the default border color of the text field.
- **`TextFieldStyle setDrawBackground(boolean drawBackground)`**: Sets whether the background should be drawn.
- **`TextFieldStyle setCursorBlinkInterval(int cursorBlinkInterval)`**: Sets the cursor blink interval in milliseconds.
- **`TextFieldStyle setCursorCharacter(String cursorCharacter)`**: Sets the character used to represent the cursor.

## Example Usage

To create a customized text field style, you can use the builder methods provided:

```java
TextFieldStyle style = TextFieldStyle.create()
    .setFocusBackgroundColor(0xFF00FF00) // Green background on focus
    .setFocusTextColor(0xFFFFFFFF)        // White text on focus
    .setCursorCharacter("|");              // Use '|' as cursor character
```