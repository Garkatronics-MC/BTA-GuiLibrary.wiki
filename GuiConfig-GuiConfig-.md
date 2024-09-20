The configuration class for **GUIs** that extends {@link Config}. It provides settings specific to GUI configurations, such as whether to use **unique SIDs** for GUI elements.

## Methods

### `create()`
- **Description:** Creates a new instance of `GuiConfig`.
- **Return:** A new instance of `GuiConfig`.

### `isUseSIDs()`
- **Description:** Checks if unique SIDs are used for GUI elements.
- **Return:** `true` if SIDs are used; `false` otherwise.

### `setUseSIDs(boolean useSIDs)`
- **Description:** Sets whether to use unique SIDs for GUI elements.
- **Parameters:** 
  - `useSIDs`: A boolean value indicating if SIDs should be used.
- **Return:** The current instance of `GuiConfig` for method chaining.
