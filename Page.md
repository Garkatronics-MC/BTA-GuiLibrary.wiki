# Page Class

The `Page` class serves as a base class for creating custom pages within the framework. It manages a collection of elements, their configuration, and rendering within the page. This class provides functionality to handle layout, content addition, and element positioning.

## Key Features

- **Content Management**: Add, retrieve, and manage elements on the page.
  
- **Configuration**: Set and use configuration settings to control layout and rendering.

- **Rendering**: Handle the rendering of elements, including positioning based on configuration.

- **Mouse Interaction**: Track mouse coordinates and update elements accordingly.

## Methods

- **`void addContent(IElement... elements)`**  
  Adds elements to the page, ensuring that no duplicate SIDs exist if configured.

- **`List<IElement> getElementsInGroup(String group)`**  
  Retrieves elements belonging to a specific group.

- **`IElement getElementWithSid(String sid)`**  
  Finds and returns an element with the specified SID.

- **`void setxSize(int xSize)`**  
  Sets the X size of the page.

- **`int getxSize()`**  
  Returns the X size of the page.

- **`void setXYWH(int xSize, int ySize, int width, int height)`**  
  Sets the dimensions and size of the page.

- **`void config(GuiConfig config)`**  
  Configures the page with a `GuiConfig` object.

- **`void render()`**  
  Renders the page content, positioning elements based on configuration.

- **`void update()`**  
  Updates all updatable elements on the page.

- **`int getMouseX()`**  
  Returns the current mouse X coordinate.

- **`void setMouseX(int mouseX)`**  
  Sets the mouse X coordinate.

- **`int getMouseY()`**  
  Returns the current mouse Y coordinate.

- **`void setMouseY(int mouseY)`**  
  Sets the mouse Y coordinate.
