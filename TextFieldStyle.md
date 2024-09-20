# TextFieldStyle Class

Configuration class for text fields, including settings for colors, background drawing, and cursor properties.

## Methods

### `create()`
- **Description:** Creates a new instance of `TextFieldStyle`.
- **Return:** A new instance of `TextFieldStyle`.

### Getters

#### `getFocusBackgroundColor()`
- **Description:** Gets the background color when the text field is focused.
- **Return:** The background color in ARGB format.

#### `getFocusTextColor()`
- **Description:** Gets the text color when the text field is focused.
- **Return:** The text color in ARGB format.

#### `getFocusBorderColor()`
- **Description:** Gets the border color when the text field is focused.
- **Return:** The border color in ARGB format.

#### `getDefaultBackgroundColor()`
- **Description:** Gets the default background color of the text field.
- **Return:** The default background color in ARGB format.

#### `getDefaultTextColor()`
- **Description:** Gets the default text color of the text field.
- **Return:** The default text color in ARGB format.

#### `getDefaultBorderColor()`
- **Description:** Gets the default border color of the text field.
- **Return:** The default border color in ARGB format.

#### `isDrawBackground()`
- **Description:** Checks if the background should be drawn.
- **Return:** `true` if the background should be drawn; `false` otherwise.

#### `getCursorBlinkInterval()`
- **Description:** Gets the cursor blink interval.
- **Return:** The cursor blink interval in milliseconds.

#### `getCursorCharacter()`
- **Description:** Gets the character used to represent the cursor.
- **Return:** The cursor character as a `String`.

### Setters

#### `setFocusBackgroundColor(int focusBackgroundColor)`
- **Description:** Sets the background color when the text field is focused.
- **Parameters:** 
  - `focusBackgroundColor`: The background color in ARGB format.
- **Return:** The current instance of `TextFieldStyle` for method chaining.

#### `setFocusTextColor(int focusTextColor)`
- **Description:** Sets the text color when the text field is focused.
- **Parameters:** 
  - `focusTextColor`: The text color in ARGB format.
- **Return:** The current instance of `TextFieldStyle` for method chaining.

#### `setFocusBorderColor(int focusBorderColor)`
- **Description:** Sets the border color when the text field is focused.
- **Parameters:** 
  - `focusBorderColor`: The border color in ARGB format.
- **Return:** The current instance of `TextFieldStyle` for method chaining.

#### `setDefaultBackgroundColor(int defaultBackgroundColor)`
- **Description:** Sets the default background color of the text field.
- **Parameters:** 
  - `defaultBackgroundColor`: The default background color in ARGB format.
- **Return:** The current instance of `TextFieldStyle` for method chaining.

#### `setDefaultTextColor(int defaultTextColor)`
- **Description:** Sets the default text color of the text field.
- **Parameters:** 
  - `defaultTextColor`: The default text color in ARGB format.
- **Return:** The current instance of `TextFieldStyle` for method chaining.

#### `setDefaultBorderColor(int defaultBorderColor)`
- **Description:** Sets the default border color of the text field.
- **Parameters:** 
  - `defaultBorderColor`: The default border color in ARGB format.
- **Return:** The current instance of `TextFieldStyle` for method chaining.

#### `setDrawBackground(boolean drawBackground)`
- **Description:** Sets whether the background should be drawn.
- **Parameters:** 
  - `drawBackground`: A boolean indicating if the background should be drawn.
- **Return:** The current instance of `TextFieldStyle` for method chaining.

#### `setCursorBlinkInterval(int cursorBlinkInterval)`
- **Description:** Sets the cursor blink interval.
- **Parameters:** 
  - `cursorBlinkInterval`: The interval in milliseconds at which the cursor blinks.
- **Return:** The current instance of `TextFieldStyle` for method chaining.

#### `setCursorCharacter(String cursorCharacter)`
- **Description:** Sets the character used to represent the cursor.
- **Parameters:** 
  - `cursorCharacter`: The cursor character as a `String`.
- **Return:** The current instance of `TextFieldStyle` for method chaining.
