Configuration class for page GUIs that extends {@link Config}. It provides settings specific to page GUIs, such as whether to adjust the page size based on the window size.

## Methods

### `create()`
- **Description:** Creates a new instance of `PageGuiConfig`.
- **Return:** A new instance of `PageGuiConfig`.

### `isUseWindowSizeAsSize()`
- **Description:** Checks if the page size is set to match the window size.
- **Return:** `true` if the page size matches the window size; `false` otherwise.

### `setUseWindowSizeAsSize(boolean useWindowSizeAsSize)`
- **Description:** Sets whether the page size should match the window size.
- **Parameters:** 
  - `useWindowSizeAsSize`: A boolean value indicating if the page size should match the window size.
- **Return:** The current instance of `PageGuiConfig` for method chaining.
