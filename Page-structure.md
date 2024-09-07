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

# Router Class

The `Router` class manages the navigation between different pages in the application. It allows for registering routes, navigating between them, and rendering the currently active page.

## Key Features

- **Route Management**: Register paths and associate them with specific pages.
  
- **Navigation**: Switch between pages based on the route path.

- **Rendering**: Render the currently active page.

- **Page Updates**: Update the current page with mouse coordinates.

## Methods

- **`void registerRoute(String path, Page page)`**  
  Registers a route with a specific page.

- **`void navigateTo(String path)`**  
  Navigates to the page associated with the given path. If the path is not found, a 404 error is printed.

- **`void renderCurrentPage()`**  
  Renders the currently active page. Should be called in a loop to continuously render the page.

- **`void updatePage(int mx, int my)`**  
  Updates the current page with the mouse coordinates.

- **`Page getCurrentPage()`**  
  Returns the current page, or null if no page is currently selected.

---

# PageGui Class

The `PageGui` class extends `GuiContainer` and integrates with the `Router` to manage page rendering and user interactions within a Minecraft GUI. It allows for dynamic resizing and updates based on user input.

## Key Features

- **Router Integration**: Manages page navigation and rendering using a static `Router` instance.
  
- **Dynamic Resizing**: Adjusts the size of the GUI based on Minecraft's resolution and emits resize events.

- **Mouse Handling**: Tracks mouse coordinates for interaction within the GUI.

## Methods

- **`void config(PageGuiConfig config)`**  
  Sets the configuration for the page GUI.

- **`void update()`**  
  Updates the GUI based on the current resolution and mouse coordinates. Emits a resize signal if the dimensions change.

- **`void drawGuiContainerBackgroundLayer(float f)`**  
  Called to render the background layer of the GUI. Updates and renders the current page.

- **`void drawScreen(int mouseX, int mouseY, float partialTick)`**  
  Called to render the screen. Updates mouse coordinates for interaction.

- **`void drawGuiContainerForegroundLayer()`**  
  Called to render the foreground layer of the GUI. 

## Signals

- **`Signal<Tuple<Integer, Integer>> onResize`**  
  Emits a signal with the new width and height whenever the GUI is resized.
