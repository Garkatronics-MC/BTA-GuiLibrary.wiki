## 2.0.0 Main changes
This update is so big.

* XML Support as HTML
* YAML Support as CSS
* Other changes and features

Why xml and yaml are so important?
Because is more easier and fast way to build your GUI without loops and maths

BUI implements a "DOM" (Document Object Model) and Styling sheets, this means you could use this:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<root xmlns="GUI-LIBRARY-HTML-SCHEMA">

    <link src="/assets/guilib/uis/defaults/defaults.yaml"/>
    <link src="/assets/guilib/uis/UIbui/styles.yaml"/>

    <body>
        <div id="mainContainer">
            <label id="mainTitle" maxTextLength="1000">Welcome to BUI</label>

            <button id="backButton">
                <label>
                    x
                </label>
            </button>
            <label id="copyright">
                @Garkatron
            </label>
            <panel id="centerContainer">
                <expandableButton id="detectedProjectsButton">
                    <label>
                        Detected Projects
                    </label>
                </expandableButton>
            </panel>
        </div>

    </body>

</root>

```yaml
SharedProperties:
  textShadow: false

# Selectors

Select:

  - at: expandablebutton
    panelLengthX: 80
    childrenPlacement: CENTER
    panelLengthY: 10
    border: -1px 000000

  - at: .bui.options.pathButton
    width: 100%
    childrenPlacement: CENTER
    backgroundColor: "FF0000"

  - at: $mainContainer
    width: 100%
    height: 100%
    backgroundColor: "585250"

  - at: $centerContainer
    #tileSize: 4px
    #backgroundImage: /assets/guilib/textures/gui/themes/default/SmallTinyPanel.png
    panelLengthY: 50
    panelLengthX: 80
    selfPlacement: CENTER
    childrenPlacement: CENTER

  - at: $mainTitle
    selfPlacement: TOP

    textColor: "000000"

```

```java

```
public class MainPage extends Page {

	public MainPage(Router router, String... text) {
		super(GuiLib.class, router);

		xmlPath = "/assets/guilib/uis/UIbui/index.xml";

		// ! DON'T DELETE IT
		reloadXml();
		reloadStyles();

		// ! Work here

		IButton b = (IButton) getDocument().getNodeById("detectedProjectsButton");
		b.setOnReleaseAction(
			(v) -> {
				router.navigateTo("detectedProjectsPage");
			}
		);
	}
}
```

Instead of

```java
//
// Source code recreated from a .class file by IntelliJ IDEA
// (powered by FernFlower decompiler)
//

package net.minecraft.client.gui;

import net.minecraft.client.input.controller.ControllerInput;
import net.minecraft.core.lang.I18n;
import net.minecraft.core.player.inventory.ContainerWorkbench;
import net.minecraft.core.player.inventory.InventoryPlayer;
import net.minecraft.core.world.World;
import org.lwjgl.opengl.GL11;

public class GuiCrafting extends GuiContainer {
    public GuiCrafting(InventoryPlayer inventoryplayer, World world, int i, int j, int k) {
        super(new ContainerWorkbench(inventoryplayer, world, i, j, k));
    }

    public void onClosed() {
        super.onClosed();
        this.inventorySlots.onCraftGuiClosed(this.mc.thePlayer);
    }

    protected void drawGuiContainerForegroundLayer() {
        this.fontRenderer.drawString(I18n.getInstance().translateKey("gui.crafting.label.crafting"), 28, 6, 4210752);
        this.fontRenderer.drawString(I18n.getInstance().translateKey("gui.crafting.label.inventory"), 8, this.ySize - 96 + 2, 4210752);
    }

    protected void drawGuiContainerBackgroundLayer(float f) {
        int i = this.mc.renderEngine.getTexture("/assets/minecraft/textures/gui/crafting.png");
        GL11.glColor4f(1.0F, 1.0F, 1.0F, 1.0F);
        this.mc.renderEngine.bindTexture(i);
        int j = (this.width - this.xSize) / 2;
        int k = (this.height - this.ySize) / 2;
        this.drawTexturedModalRect(j, k, 0, 0, this.xSize, this.ySize);
    }

    public void guiSpecificControllerInput(ControllerInput controller) {
        controller.craftingGuiHandler.handleCrafting(this);
    }
}


```

```java
//
// Source code recreated from a .class file by IntelliJ IDEA
// (powered by FernFlower decompiler)
//

package net.minecraft.core.player.inventory;

import java.util.List;
import net.minecraft.core.InventoryAction;
import net.minecraft.core.block.Block;
import net.minecraft.core.data.registry.Registries;
import net.minecraft.core.entity.Entity;
import net.minecraft.core.entity.player.EntityPlayer;
import net.minecraft.core.item.ItemStack;
import net.minecraft.core.player.inventory.slot.Slot;
import net.minecraft.core.player.inventory.slot.SlotCrafting;
import net.minecraft.core.world.World;

public class ContainerWorkbench extends Container {
    public InventoryCrafting craftMatrix = new InventoryCrafting(this, 3, 3);
    public IInventory craftResult = new InventoryCraftResult();
    private World field_20133_c;
    private int field_20132_h;
    private int field_20131_i;
    private int field_20130_j;

    public ContainerWorkbench(InventoryPlayer inventoryplayer, World world, int i, int j, int k) {
        this.field_20133_c = world;
        this.field_20132_h = i;
        this.field_20131_i = j;
        this.field_20130_j = k;
        this.addSlot(new SlotCrafting(inventoryplayer.player, this.craftMatrix, this.craftResult, 0, 124, 35));

        int j1;
        int l1;
        for(j1 = 0; j1 < 3; ++j1) {
            for(l1 = 0; l1 < 3; ++l1) {
                this.addSlot(new Slot(this.craftMatrix, l1 + j1 * 3, 30 + l1 * 18, 17 + j1 * 18));
            }
        }

        for(j1 = 0; j1 < 3; ++j1) {
            for(l1 = 0; l1 < 9; ++l1) {
                this.addSlot(new Slot(inventoryplayer, l1 + j1 * 9 + 9, 8 + l1 * 18, 84 + j1 * 18));
            }
        }

        for(j1 = 0; j1 < 9; ++j1) {
            this.addSlot(new Slot(inventoryplayer, j1, 8 + j1 * 18, 142));
        }

        this.onCraftMatrixChanged(this.craftMatrix);
    }

    public void onCraftMatrixChanged(IInventory iinventory) {
        this.craftResult.setInventorySlotContents(0, Registries.RECIPES.findMatchingRecipe(this.craftMatrix));
    }

    public void onCraftGuiClosed(EntityPlayer player) {
        super.onCraftGuiClosed(player);
        boolean insert = false;

        for(int i = 0; i < 9; ++i) {
            ItemStack itemstack = this.craftMatrix.getStackInSlot(i);
            if (itemstack != null) {
                this.storeOrDropItem(player, itemstack);
                insert = true;
            }
        }

        if (insert) {
            player.world.playSoundAtEntity((Entity)null, player, "random.insert", 0.1F, 1.0F);
        }

    }

    public boolean isUsableByPlayer(EntityPlayer entityplayer) {
        if (this.field_20133_c.getBlockId(this.field_20132_h, this.field_20131_i, this.field_20130_j) != Block.workbench.id) {
            return false;
        } else {
            return entityplayer.distanceToSqr((double)this.field_20132_h + 0.5, (double)this.field_20131_i + 0.5, (double)this.field_20130_j + 0.5) <= 64.0;
        }
    }

    public List<Integer> getMoveSlots(InventoryAction action, Slot slot, int target, EntityPlayer player) {
        if (slot.id == 0) {
            return this.getSlots(0, 1, false);
        } else if (slot.id >= 1 && slot.id < 9) {
            return this.getSlots(1, 9, false);
        } else {
            if (action == InventoryAction.MOVE_SIMILAR) {
                if (slot.id >= 10 && slot.id <= 45) {
                    return this.getSlots(10, 36, false);
                }
            } else {
                if (slot.id >= 10 && slot.id <= 36) {
                    return this.getSlots(10, 27, false);
                }

                if (slot.id >= 37 && slot.id <= 45) {
                    return this.getSlots(37, 9, false);
                }
            }

            return null;
        }
    }

    public List<Integer> getTargetSlots(InventoryAction action, Slot slot, int target, EntityPlayer player) {
        if (slot.id >= 10 && slot.id <= 45) {
            if (target == 1) {
                return this.getSlots(1, 9, false);
            } else if (slot.id >= 10 && slot.id <= 36) {
                return this.getSlots(37, 9, false);
            } else {
                return slot.id >= 37 && slot.id <= 45 ? this.getSlots(10, 27, false) : null;
            }
        } else {
            return slot.id == 0 ? this.getSlots(10, 36, true) : this.getSlots(10, 36, false);
        }
    }
}

```

To make your functional gui

## XML

## YAML

## Basic Classes

## Setup


## The GUI of your block

First I want explain some stuff...

If you want use **BUI** for the GUI of your block, `AdvancedContainer` and `AdvancedGuiContainer` are the clases you need.

The first one it's the classic container of your block, that's manage the logic of it.
And the second one is the classic gui of your block but so much enhanced and changed the way of work.