# Config Class

A generic configuration class used for setting up and managing configuration options such as themes and placements. It supports subclass-specific configurations using generics.

## Methods

### `create(Class<T> clazz)`
- **Description:** Creates a new instance of the specified subclass of `Config`.
- **Parameters:** 
  - `clazz`: The class of the config type to create.
- **Return:** A new instance of the specified config type.
- **Throws:** `RuntimeException` if instantiation fails.

### `getChildrenPlacement()`
- **Description:** Returns the current {@link Placement} value.
- **Return:** The current `ChildrenPlacement`.

### `setChildrenPlacement(Placement placement)`
- **Description:** Sets the placement configuration.
- **Parameters:** 
  - `placement`: The {@link Placement} value to set.
- **Return:** The current instance of the config for method chaining.
