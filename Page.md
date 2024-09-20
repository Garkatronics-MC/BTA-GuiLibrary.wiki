The **Page** class serves as a base class for creating custom pages in the application. It manages the layout, rendering, and elements contained within a page. By inheriting from this class, developers can create specific pages with custom content and behavior.

## Description

The **Page** class facilitates the organization and management of UI elements, allowing for easy rendering and interaction within the application. It provides methods for handling the content of the page, positioning elements, and responding to user input.

## Features

- **Element Management**: Allows adding elements to the page while ensuring unique identifiers (SIDs) if configured.
- **Rendering**: Renders the content of the page and positions elements based on their configuration.
- **Group Management**: Retrieves elements belonging to specific groups.
- **Dynamic Resizing**: Responds to resize events to reposition elements accordingly.
- **Mouse Interaction**: Tracks mouse coordinates for interactive elements.
- **Update Handling**: Updates all updatable elements on the page.

## Main Methods

### Element Management

- **`addContent(IElement... elements)`**: Adds elements to the page while checking for unique SIDs.
- **`getElementsInGroup(String group)`**: Retrieves a list of elements that belong to a specific group.
- **`getElementWithSid(String sid)`**: Finds and returns an element with the specified SID.

### Rendering and Updating

- **`render()`**: Renders the content of the page, positioning elements based on their configuration.
- **`update()`**: Updates all updatable elements on the page.

### Configuration

- **`config(GuiConfig config)`**: Configures the page with a `GuiConfig` object.

### Page Dimensions

- **Setters**: `setWidth(int width)`, `setHeight(int height)`, `setxSize(int xSize)`, `setySize(int ySize)`, `setXYWH(int xSize, int ySize, int width, int height)`.

### Mouse Coordinates

- **Getters**: `getMouseX()`, `getMouseY()`.
- **Setters**: `setMouseX(int mouseX)`, `setMouseY(int mouseY)`.

## Example Usage

To create a custom page, you would extend the **Page** class and implement your specific content and behavior:

```java
public class CustomPage extends Page {

    public CustomPage(Router router) {
        super(router);
        // Initialize your page here
    }

    @Override
    public void render() {
        super.render();
        // Add custom rendering logic
    }

    // Add additional methods or overrides as needed
}
