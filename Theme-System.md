# ThemeManager Class

The `ThemeManager` class manages GUI themes and their associated textures. It allows you to define and retrieve different themes, each with specific texture mappings for various GUI elements.

## Key Features

- **Singleton Pattern**: The `ThemeManager` follows the singleton design pattern, ensuring that only one instance of the class is created. You can access this instance via the `getInstance()` method.

- **Default Themes**: Upon initialization, the class sets up default themes, including "VANILLA" and "DARK", with predefined mappings of element names to texture file paths.

- **Add and Retrieve Themes**:
  - **`addTheme(String name, Map<String, String> properties)`**: Adds a new theme with the given name and texture mappings. The `properties` map associates element names with their corresponding texture file paths.
  - **`getProperties(String themeName)`**: Retrieves the texture mappings for a specified theme. If the theme does not exist, it returns an empty map.

## Methods

- **`getInstance()`**: 
  - **Returns**: The singleton instance of `ThemeManager`.

- **`addTheme(String name, Map<String, String> properties)`**: 
  - **Parameters**:
    - `name`: The name of the theme.
    - `properties`: A map where keys are element names and values are texture file paths.
  - **Description**: Adds a new theme to the manager.

- **`getProperties(String themeName)`**: 
  - **Parameters**:
    - `themeName`: The name of the theme to retrieve.
  - **Returns**: A map of texture file paths for the specified theme. Returns an empty map if the theme is not found.

## Example Usage

```java
ThemeManager themeManager = ThemeManager.getInstance();
Map<String, String> vanillaProperties = themeManager.getProperties("VANILLA");
themeManager.addTheme("NEW_THEME", new HashMap<String, String>() {{
    put("NewElement", "assets/textures/gui/NewElement.png");
}});
