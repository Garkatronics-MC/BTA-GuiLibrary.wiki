# ChildrenPlacement Enum

The `ChildrenPlacement` enum defines various placement options for child elements within a parent element. These placements determine how child elements are positioned relative to their parent.

## Enum Constants

- **`TOP_LEFT`**: Position the child element at the top-left corner of the parent.
- **`BOTTOM_LEFT`**: Position the child element at the bottom-left corner of the parent.
- **`TOP_RIGHT`**: Position the child element at the top-right corner of the parent.
- **`BOTTOM_RIGHT`**: Position the child element at the bottom-right corner of the parent.
- **`CENTER`**: Center the child element within the parent.
- **`LEFT`**: Align the child element to the left side of the parent.
- **`RIGHT`**: Align the child element to the right side of the parent.
- **`TOP`**: Align the child element to the top side of the parent.
- **`BOTTOM`**: Align the child element to the bottom side of the parent.
- **`NONE`**: No specific placement; default positioning.

---

# Config Class

The `Config` class serves as a generic configuration class used for setting up and managing configuration options such as themes and placement. It supports generics to allow subclass-specific configurations.

## Type Parameters

- **`T`**: The type of the subclass extending `Config`.

## Fields

- **`theme`**: The theme name, default is `"NONE"`.
- **`placement`**: The placement configuration for child elements, default is `ChildrenPlacement.NONE`.

## Methods

### Static Methods

- **`create(Class<T> clazz)`**: Creates a new instance of the specified subclass of `Config`. This method uses reflection to instantiate the class.

  **Parameters:**
  - `clazz` - The class of the config type to create.

  **Returns:**
  - A new instance of the specified config type.

  **Throws:**
  - `RuntimeException` if instantiation fails.

### Instance Methods

- **`getPlacement()`**: Returns the current `ChildrenPlacement` value.

  **Returns:**
  - The current `ChildrenPlacement`.

- **`setPlacement(ChildrenPlacement placement)`**: Sets the placement configuration.

  **Parameters:**
  - `placement` - The `ChildrenPlacement` value to set.

  **Returns:**
  - The current instance of the config for method chaining.

- **`setTheme(String theme)`**: Sets the theme for the config.

  **Parameters:**
  - `theme` - The name of the theme to set.

  **Returns:**
  - The current instance of the config for method chaining.

- **`getTheme()`**: Returns the current theme name.

  **Returns:**
  - The current theme name as a `String`.

---

# ElementConfig Class

The `ElementConfig` class extends the generic `Config` class to provide configuration settings specific to elements. It allows the configuration of whether an element should ignore its parent’s placement settings.

## Inheritance

- Extends: `Config<ElementConfig>`

## Fields

- **`ignoreFatherPlacement`**: Indicates whether the element should ignore its parent's placement settings.

## Methods

### Static Methods

- **`create()`**: Creates a new instance of `ElementConfig`.

  **Returns:**
  - A new instance of `ElementConfig`.

### Instance Methods

- **`isIgnoreFatherPlacement()`**: Checks if the element is set to ignore its parent's placement.

  **Returns:**
  - `true` if the element should ignore parent placement; `false` otherwise.

- **`setIgnoreFatherPlacement(boolean ignoreFatherPlacement)`**: Sets whether the element should ignore its parent's placement settings.

  **Parameters:**
  - `ignoreFatherPlacement` - A boolean value indicating if the element should ignore parent placement.

  **Returns:**
  - The current instance of `ElementConfig` for method chaining.

---

# GuiConfig Class

The `GuiConfig` class extends the generic `Config` class to provide configuration settings specific to GUIs. It includes options for using SIDs (unique identifiers) for elements within the GUI.

## Inheritance

- Extends: `Config<GuiConfig>`

## Fields

- **`useSIDs`**: Determines whether to use SIDs for elements within the GUI.

## Methods

### Static Methods

- **`create()`**: Creates a new instance of `GuiConfig`.

  **Returns:**
  - A new instance of `GuiConfig`.

### Instance Methods

- **`isUseSIDs()`**: Checks if SIDs are used for GUI elements.

  **Returns:**
  - `true` if SIDs are used; `false` otherwise.

- **`setUseSIDs(boolean useSIDs)`**: Sets whether to use SIDs for GUI elements.

  **Parameters:**
  - `useSIDs` - A boolean value indicating if SIDs should be used.

  **Returns:**
  - The current instance of `GuiConfig` for method chaining.

---

# PageGuiConfig Class

The `PageGuiConfig` class extends the generic `Config` class to provide configuration settings specific to page GUIs. It includes options for adjusting the size of the page based on the window size.

## Inheritance

- Extends: `Config<PageGuiConfig>`

## Fields

- **`useWindowSizeAsSize`**: Determines whether the size of the page should be set according to the window size.

## Methods

### Static Methods

- **`create()`**: Creates a new instance of `PageGuiConfig`.

  **Returns:**
  - A new instance of `PageGuiConfig`.

### Instance Methods

- **`isUseWindowSizeAsSize()`**: Checks if the page size is set to match the window size.

  **Returns:**
  - `true` if the page size matches the window size; `false` otherwise.

- **`setUseWindowSizeAsSize(boolean useWindowSizeAsSize)`**: Sets whether the page size should match the window size.

  **Parameters:**
  - `useWindowSizeAsSize` - A boolean value indicating if the page size should match the window size.

  **Returns:**
  - The current instance of `PageGuiConfig` for method chaining.
