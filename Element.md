# IElement Interface

## Key Interfaces and Classes

### `IElement`

The `IElement` interface represents a graphical element in the GUI. It defines methods for:

- **Texture Management**: 
  - `getTexture()`, `setTexture(Texture texture)`
- **Positioning**: 
  - `getX()`, `getY()`, `setPosition(int x, int y)`, `setGlobalPosition(int gx, int gy)`, `setPosition(Placement placement)`
- **Child Management**: 
  - `getChildren()`, `addChild(IElement child)`, `addChildren(IElement... children)`, `modifyChildren(IChildrenLambda lambda)`
- **Configuration**: 
  - `config(IElementConfigLambda<ElementConfig> configLambda)`, `getConfig()`
- **Element Identification**:
  - `getSid()`, `setSid(String sid)`, `getGroup()`, `setGroup(String group)`
- **Drawing**: 
  - `draw()` to render the element and its children.

### `Element` (Abstract Class)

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