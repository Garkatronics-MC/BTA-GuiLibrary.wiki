# ElementConfig Class

Configuration class for elements that extends {@link Config}. It provides additional settings specific to elements, such as whether an element should ignore its parent's placement settings.

## Methods

### `create()`
- **Description:** Creates a new instance of `ElementConfig`.
- **Return:** A new instance of `ElementConfig`.

### `isIgnoredParentPlacement()`
- **Description:** Checks if the element is set to ignore its parent's placement.
- **Return:** `true` if the element should ignore parent placement; `false` otherwise.

### `setIgnoreParentPlacement(boolean ignoreParentPlacement)`
- **Description:** Sets whether the element should ignore its parent's placement settings.
- **Parameters:** 
  - `ignoreParentPlacement`: A boolean value indicating if the element should ignore parent placement.
- **Return:** The current instance of `ElementConfig` for method chaining.

### `isCentered()`
- **Description:** Checks if the texture should be centered on the element.
- **Return:** `true` if the texture should be centered; `false` otherwise.

### `setCentered(boolean centered)`
- **Description:** Sets whether the texture should be centered on the element.
- **Parameters:** 
  - `centered`: A boolean value indicating if the texture should be centered.
- **Return:** The current instance of `ElementConfig` for method chaining.

### `getYPlacementOffset()`
- **Description:** Gets the Y offset for placement adjustments.
- **Return:** The Y offset for placement adjustments.

### `setYPlacementOffset(int yPlacementOffset)`
- **Description:** Sets the Y offset for placement adjustments.
- **Parameters:** 
  - `yPlacementOffset`: The Y offset to set.
- **Return:** The current instance of `ElementConfig` for method chaining.

### `getXPlacementOffset()`
- **Description:** Gets the X offset for placement adjustments.
- **Return:** The X offset for placement adjustments.

### `setXPlacementOffset(int xPlacementOffset)`
- **Description:** Sets the X offset for placement adjustments.
- **Parameters:** 
  - `xPlacementOffset`: The X offset to set.
- **Return:** The current instance of `ElementConfig` for method chaining.

### `clone()`
- **Description:** Creates a clone of the current configuration.
- **Return:** A new `ElementConfig` instance with the same settings.

### `toString()`
- **Description:** Returns a string representation of the current `ElementConfig`.
- **Return:** A string summarizing the configuration values.
