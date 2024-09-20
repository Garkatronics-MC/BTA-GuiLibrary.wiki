# IElement Interface

The `IElement` interface defines the methods and behavior of a **graphical element** in the GUI (Graphical User Interface). It provides functionality for managing **textures**, **positioning**, **configuration**, and the hierarchy of **child elements**.

## Main Methods

### `Texture getTexture()`
Retrieves the **texture** of the element.

- **Returns:** `Texture` - The current texture of the element.
  
### `IElement setTexture(Texture texture)`
Sets a new **texture** for the element.

- **Parameter:** `Texture texture` - The texture to be applied to the element.
- **Returns:** `IElement` - The current instance of the element, allowing for method chaining.

### `int getX()`
Gets the **local X coordinate** of the element.

- **Returns:** `int` - The current X position.

### `int getY()`
Gets the **local Y coordinate** of the element.

- **Returns:** `int` - The current Y position.

### `IElement setPosition(int x, int y)`
Sets the **local position** of the element at the given X and Y coordinates.

- **Parameter:** `int x` - The new X position.
- **Parameter:** `int y` - The new Y position.
- **Returns:** `IElement` - The current instance of the element.

### `IElement setPosition(Placement placement)`
Sets the position of the element using a `Placement` object.

- **Parameter:** `Placement placement` - The object defining the placement of the element.
- **Returns:** `IElement` - The current instance of the element.

### `IElement setGlobalPosition(int gx, int gy)`
Sets the **global position** of the element at the specified X and Y coordinates.

- **Parameter:** `int gx` - The global X position.
- **Parameter:** `int gy` - The global Y position.
- **Returns:** `IElement` - The current instance of the element.

### `Placement getPlacement()`
Gets the current **placement** configuration of the element.

- **Returns:** `Placement` - The `Placement` object that defines the element's position.

### `int getWidth()`
Gets the **width** of the element based on its texture.

- **Returns:** `int` - The width of the element.

### `int getHeight()`
Gets the **height** of the element based on its texture.

- **Returns:** `int` - The height of the element.

### `ElementConfig getConfig()`
Retrieves the element's configuration, represented by an `ElementConfig` object.

- **Returns:** `ElementConfig` - The element's configuration object.

### `IElement config(IElementConfigLambda<ElementConfig> configLambda)`
Applies a configuration to the element using a lambda function. Example:
- ```java
config(c -> c
            .setChildrenPlacement(Placement.CENTER)  // Set the placement of children
            .setSomeOtherProperty(true)              // Example of setting another property
        );
```

- **Parameter:** `IElementConfigLambda<ElementConfig> configLambda` - The lambda function that applies the configuration.
- **Returns:** `IElement` - The current instance of the element.

### `List<IElement> getChildren()`
Gets the list of **child elements** associated with this element.

- **Returns:** `List<IElement>` - A list of child elements.

### `IElement addChildren(IElement... children)`
Adds multiple **child elements** to this element.

- **Parameter:** `IElement... children` - The child elements to be added.
- **Returns:** `IElement` - The current instance of the element.

### `IElement addChild(IElement child)`
Adds a single **child element** to this element.

- **Parameter:** `IElement child` - The child element to be added.
- **Returns:** `IElement` - The current instance of the element.

### `void setMc(Minecraft mc)`
Sets the **Minecraft instance** for the element.

- **Parameter:** `Minecraft mc` - The Minecraft instance to set.

### `boolean hasDependency()`
Checks if the element has any **dependencies** set (e.g., the Minecraft instance).

- **Returns:** `boolean` - `true` if dependencies are set, `false` otherwise.

### `void draw()`
Draws the element. This includes drawing the **texture** and any **child elements**.

### `IElement setPositioned(boolean positioned)`
Marks the element as **positioned** or not.

- **Parameter:** `boolean positioned` - Set to `true` if the element is positioned.
- **Returns:** `IElement` - The current instance of the element.

### `boolean isPositioned()`
Checks if the element has been **positioned**.

- **Returns:** `boolean` - `true` if the element is positioned, `false` otherwise.

### `String getGroup()`
Gets the **group** to which this element belongs.

- **Returns:** `String` - The group name of the element.

### `IElement setGroup(String group)`
Sets the **group** of the element.

- **Parameter:** `String group` - The group name to set.
- **Returns:** `IElement` - The current instance of the element.

### `String getSid()`
Gets the **Session Identifier (SID)** of the element.

- **Returns:** `String` - The SID of the element.

### `IElement setSid(String sid)`
Sets the **Session Identifier (SID)** for the element.

- **Parameter:** `String sid` - The SID to set.
- **Returns:** `IElement` - The current instance of the element.

### `int getGx()`
Gets the **global X coordinate** of the element.

- **Returns:** `int` - The global X position.

### `int getGy()`
Gets the **global Y coordinate** of the element.

- **Returns:** `int` - The global Y position.

### `IElement getParent()`
Retrieves the **parent element** of this element.

- **Returns:** `IElement` - The parent element.

### `void setParent(IElement parent)`
Sets the **parent element** for this element.

- **Parameter:** `IElement parent` - The parent element to set.

### `IElement modifyChildren(IChildrenLambda lambda)`
Modifies the **child elements** using a lambda function.

- **Parameter:** `IChildrenLambda lambda` - The lambda function used to modify the child elements.
- **Returns:** `IElement` - The current instance of the element.

### `IElement modifyChild(int index, IChildLambda lambda)`
Modifies a specific **child element** at the given index using a lambda function.

- **Parameter:** `int index` - The index of the child element to modify.
- **Parameter:** `IChildLambda lambda` - The lambda function used to modify the child element.
- **Returns:** `IElement` - The current instance of the element.

### `IElement getElementWithSid(String sid)`
Retrieves the **child element** with the specified SID.

- **Parameter:** `String sid` - The SID of the child element to find.
- **Returns:** `IElement` - The child element with the given SID, or `null` if not found.

### `List<IElement> getElementsInGroup(String group)`
Gets a list of child elements that belong to the specified **group**.

- **Parameter:** `String group` - The group name to filter the child elements by.
- **Returns:** `List<IElement>` - A list of child elements in the given group.


# `Element` (Abstract Class)

`Element` is an abstract implementation of the `IElement` interface. It provides concrete methods for:

- **Rendering**: Implements the `draw()` method to render both the element and its children.
- **Child Management**: Handles adding, modifying, and positioning child elements.
- **Position Handling**: 
  - `setPosition(int x, int y)` adjusts the local and global position of the element.
  - `setGlobalPosition(int gx, int gy)` updates global coordinates and ensures children are positioned relative to the parent.
- **Error Handling**: Throws exceptions if dependencies, such as the Minecraft instance, are missing.

---

## Example Usage

Below is an example of how you can implement an element using the `Element` class.

```java
public class CustomElement extends Element {

    public CustomElement(Texture texture) {
        super(texture);
    }

    @Override
    public void drawIt() {
        super.drawIt();
        // Custom drawing logic here
    }
}
```

## Intended Usage

The `Element` class serves as a flexible base for GUI components. Extend this class to create custom GUI elements with consistent handling of textures, positions, and configurations.