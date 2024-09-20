# AdvancedContainer Class

The `AdvancedContainer` class extends Minecraft's `Container` to manage custom inventory slots for both player inventory and a general inventory. It integrates slots based on the provided `Page` content and inventory objects. 

## Constructor

### `AdvancedContainer(IElementFather page, IInventory playerInventory, IInventory inventory)`

Constructs an `AdvancedContainer` instance and sets up slots for both the player's inventory and a general inventory based on the `Page` content. 

> **Note**: This class should be extended when passing a container to the superclass of `PageGui`. Make sure to pass an instance of `AdvancedContainer` as the container to `PageGui`.

- **Parameters**:
  - `page`: The `Page` object containing the elements that define the slots.
  - `playerInventory`: The `IInventory` instance representing the player's inventory.
  - `inventory`: The `IInventory` instance representing the general inventory (log pile).

## Methods

### `private void addSlots(List<IElement> elements, IInventory inventory)`

Adds slots to the general inventory based on the provided elements.

- **Parameters**:
  - `elements`: A list of `IElement` objects representing the elements to be added as slots.
  - `inventory`: The `IInventory` instance where the log pile slots will be created.

### `private void addPlayerInventorySlots(List<IElement> elements, IInventory playerInventory)`

Adds slots to the player's inventory based on the provided elements.

- **Parameters**:
  - `elements`: A list of `IElement` objects representing the elements to be added as slots.
  - `playerInventory`: The `IInventory` instance where the player inventory slots will be created.
