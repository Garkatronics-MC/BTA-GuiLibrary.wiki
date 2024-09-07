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
  Sets both the X and Y position of the element.

### Size Management
- **`int getWidth()`**  
  Retrieves the width of the element.

- **`int getHeight()`**  
  Retrieves the height of the element.

### Configuration
- **`ElementConfig getConfig()`**  
  Retrieves the element's configuration.

- **`void setConfig(ElementConfig config)`**  
  Sets the element's configuration.

- **`IElement config(ElementConfig config)`**  
  Sets the configuration and returns the element instance.

### Child Element Management
- **`List<IElement> getChildren()`**  
  Retrieves the list of child elements.

- **`IElement setChildren(IElement... children)`**  
  Sets the child elements.

- **`IElement addChildren(IElement... children)`**  
  Adds child elements.

### Dependencies
- **`void setMc(Minecraft mc)`**  
  Sets the Minecraft instance.

- **`boolean hasDependency()`**  
  Checks if the element has dependencies.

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
  Retrieves the element's group.

- **`String getSid()`**  
  Retrieves the session identifier (SID) of the element.

- **`IElement setSid(String sid)`**  
  Sets the session identifier (SID).

- **`IElement setGroup(String group)`**  
  Sets the group for the element.

---

# Element Class

The `Element` class is an abstract base for GUI elements, implementing the `IElement` interface. It provides texture handling, position management, child element rendering, and dependency injection. It is designed to be extended for creating specialized GUI elements.

## Key Features

- **Texture Management**: Handles the texture associated with the element and its rendering.

- **Positioning**: Manages the X and Y coordinates of the element, as well as its position relative to the screen.

- **Child Element Handling**: Supports adding and positioning nested child elements.

- **Configuration**: Integrates with `ElementConfig` for theme and placement configurations.

- **Dependency Injection**: Injects necessary dependencies, such as the Minecraft instance, into child elements.

- **Rendering**: Renders the element and its children, considering various placements.

## Intended Usage

The `Element` class serves as a flexible base for GUI components. Extend this class to create custom GUI elements with consistent handling of textures, positions, and configurations.
