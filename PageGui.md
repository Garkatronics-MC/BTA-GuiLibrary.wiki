The **PageGui** class is a GUI container designed to integrate with the **Router** for managing page rendering and user interactions within the Minecraft environment. It handles dynamic resizing and mouse input, allowing for a flexible and responsive user interface.

## Description

The **PageGui** class extends the **GuiContainer** and serves as a foundation for creating dynamic pages in the Minecraft GUI. It enables seamless navigation between different pages and manages the layout of GUI elements. By inheriting from this class, developers can create custom GUIs that respond to user interactions and adapt to screen size changes.

## Features

- **Dynamic Resizing**: Automatically updates the GUI dimensions based on the current resolution and emits resize signals.
- **Router Integration**: Manages page rendering and transitions through the integrated **Router**.
- **Mouse Input Handling**: Tracks mouse coordinates for interaction with GUI elements.
- **Custom Configuration**: Allows for configuration of GUI settings through a lambda function.

## Main Methods

### Configuration

- **`config(IPageGuiConfigLambda<PageGuiConfig> lambda)`**: Configures the GUI with a custom configuration using a lambda function.

### Update and Rendering

- **`update()`**: Updates the GUI based on the current resolution and mouse coordinates. Emits a resize signal if dimensions change.
- **`drawGuiContainerBackgroundLayer(float f)`**: Called to render the background layer of the GUI and updates the current page.
- **`drawScreen(int mouseX, int mouseY, float partialTick)`**: Called to render the screen, updating mouse coordinates for interaction.
- **`drawGuiContainerForegroundLayer()`**: Called to render the foreground layer of the GUI.

## Example Usage

To create a custom page GUI, you would extend the **PageGui** class and implement your specific logic:

```java
package deus.guilib.atest.example.exampleGui;

import deus.guilib.routing.Page;
import deus.guilib.user.PageGui;
import net.minecraft.core.player.inventory.IInventory;

public class ExampleGui extends PageGui {
	private static final Page page = new ExamplePage(router);


	static {
		router.registerRoute("0ºhome", page);
		router.navigateTo("0ºhome");
	}

	public ExampleGui(IInventory playerInventory, IInventory inventory) {
		super(new ExampleContainer(page, playerInventory, inventory));

		//this.xSize = 176;
		//this.ySize = 166;

		config(
			c -> c.setUseWindowSizeAsSize(true) // By default, (this is an example)
		);
	}

}
```