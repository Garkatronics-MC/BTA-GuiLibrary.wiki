The `ThemeManager` class manages GUI themes and their associated textures. It allows you to define and retrieve different themes, each with specific texture mappings for various GUI elements.

## Key Features

- **Singleton Pattern**: The `ThemeManager` follows the singleton design pattern, ensuring that only one instance of the class is created. You can access this instance via the `getInstance()` method.

- **Default Themes**: Upon initialization, the class sets up default themes, including "VANILLA" and "DARK," with predefined mappings of element names to texture file paths.

- **Add and Retrieve Themes**:
  - **`addTheme(String name, Map<String, String> properties)`**: Adds a new theme with the given name and texture mappings. The `properties` map associates element names with their corresponding texture file paths.
  - **`getProperties(String themeName)`**: Retrieves the texture mappings for a specified theme. If the theme does not exist, it returns an empty map.

## Integration with `Element` Class

The `ThemeManager` is integrated into the `Element` class through the `drawIt` function. This function automatically applies the textures from the current theme.

- **Configuration**: You can control whether the theme textures are used by configuring the `Element` instance with `ElementConfig`. This allows you to enable or disable theme-based texture application based on your needs.

## Adding Custom Themes

To add a custom theme, use `ClassName.class.getSimpleName()` as the key for the texture mappings. This ensures that the texture mappings are correctly associated with the element classes. 

### Example

Here’s an example of how to add a custom theme with texture mappings for a class named `CustomElement`:

```java
import java.util.HashMap;
import java.util.Map;

// Create a new theme with custom texture mappings
Map<String, String> customThemeProperties = new HashMap<>();
customThemeProperties.put(CustomElement.class.getSimpleName(), "assets/textures/gui/CustomElement.png");
customThemeProperties.put(AnotherElement.class.getSimpleName(), "assets/textures/gui/AnotherElement.png");

// Add the custom theme to the ThemeManager
ThemeManager.getInstance().addTheme("CUSTOM_THEME", customThemeProperties);
```

> **Note**: Starting from version 1.1.0, you must pass the theme name and the name (defined when adding the texture for the theme) in the `Texture` constructor when creating an element that requests a texture.
>Example:
>```java
>new Texture("name", "theme"); // Get the texture from theme manager.
>```
