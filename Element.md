# IElement Interface

The `IElement` interface represents a GUI element with methods to manage texture, position, configuration, child elements, and dependencies.

## Methods

### Texture Management
- **`Texture getTexture()`**  
  Retrieves the element's texture.

- **`IElement setTexture(Texture texture)`**  
  Sets the element's texture.

### Position Management
- **`int getX()`**  
  Retrieves the X position of the element.

- **`IElement setX(int x)`**  
  Sets the X position of the element.

- **`int getY()`**  
  Retrieves the Y position of the element.

- **`IElement setY(int y)`**  
  Sets the Y position of the element.

- **`IElement setPosition(int x, int y)`**  
  Sets the X and Y position of the element.

### Size Management
- **`int getWidth()`**  
  Retrieves the width of the element.

- **`int getHeight()`**  
  Retrieves the height of the element.

### Configuration
- **`ElementConfig getConfig()`**  
  Retrieves the configuration of the element.

- **`void setConfig(ElementConfig config)`**  
  Sets the configuration for the element.

- **`IElement config(ElementConfig config)`**  
  Sets the configuration and returns the element instance.

### Child Element Management
- **`List<IElement> getChildren()`**  
  Retrieves the list of child elements.

- **`IElement setChildren(IElement... children)`**  
  Sets the child elements.

- **`IElement addChildren(IElement... children)`**  
  Adds child elements to the element.

### Dependencies
- **`void setMc(Minecraft mc)`**  
  Sets the Minecraft instance.

- **`boolean hasDependency()`**  
  Checks if the element has any dependencies.

### Rendering
- **`void draw()`**  
  Renders the element.

### Position State
- **`IElement setPositioned(boolean positioned)`**  
  Marks whether the element has a set position.

- **`boolean isPositioned()`**  
  Checks if the element is positioned.

### Group and ID Management
- **`String getGroup()`**  
  Retrieves the group of the element.

- **`String getSid()`**  
  Retrieves the session identifier (SID) of the element.

- **`IElement setSid(String sid)`**  
  Sets the session identifier (SID) for the element.

- **`IElement setGroup(String group)`**  
  Sets the group for the element.

---

# Element Class

The `Element` class is an abstract class designed as a base for GUI elements. It implements the `IElement` interface and provides functionality such as texture handling, position management, child element rendering, and dependency injection. This class is intended to be extended to create more specialized GUI elements.

## Key Features

- **Texture Management**: The class manages the texture associated with the element and handles drawing the element based on its texture.
  
- **Positioning**: Provides methods to set and retrieve the element's X and Y coordinates, as well as set the element's position relative to the screen.

- **Child Element Handling**: Manages child elements, allowing for the addition and positioning of nested elements.

- **Configuration**: Integrates with `ElementConfig` for setting up specific configurations related to themes and placement.

- **Dependency Injection**: Automatically injects necessary dependencies, such as the Minecraft instance, into child elements.

- **Rendering**: Provides methods to render both the element and its children, taking into account various placements (e.g., center, top, bottom).

## Intended Usage

The `Element` class serves as a flexible base for GUI components. By extending this class, developers can create custom GUI elements that follow a consistent pattern for managing textures, positions, and configurations.

