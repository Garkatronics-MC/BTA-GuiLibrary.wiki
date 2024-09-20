The `Texture` class represents a texture that can be drawn in the Minecraft client. It handles various properties such as path, dimensions, offsets, scaling, and theme management.

## Constructors

- **`Texture(String path, int width, int height)`**: Initializes a texture with a specified path, width, and height, using a default scale of 1.
- **`Texture(String path, int width, int height, int scale)`**: Initializes a texture with a specified path, width, height, and scale.
- **`Texture(String path, int width, int height, int totalTextureSize, float uvScale)`**: Initializes a texture with the specified path, width, height, total texture size, and UV scale.
- **`Texture(String path, int width, int height, int scale, int totalTextureSize, float uvScale)`**: Initializes a texture with all specified parameters.
- **`Texture(String theme, String name)`**: Initializes a texture using a theme and name.

## Getters and Setters

- **`getPath()`**: Returns the texture path.
- **`getWidth()`**: Returns the width of the texture, scaled.
- **`getHeight()`**: Returns the height of the texture, scaled.
- **`getFrameY()`**: Returns the Y offset for the texture frame.
- **`setFrameY(int offsetY)`**: Sets the Y offset for the texture frame.
- **`getFrameX()`**: Returns the X offset for the texture frame.
- **`setFrameX(int offsetX)`**: Sets the X offset for the texture frame.
- **`getScale()`**: Returns the scaling factor.
- **`setScale(int scale)`**: Sets the scaling factor.
- **`getUvScale()`**: Returns the UV scale for the texture.
- **`getTotalTextureSize()`**: Returns the total texture size.
- **`setFrames(int[][] frames)`**: Sets the frames for the texture.

## Drawing Methods

### `draw(Minecraft mc, int x, int y)`
- **Description:** Draws the texture at specified coordinates.

### `draw(Minecraft mc, int x, int y, int w, int h)`
- **Description:** Draws the texture at specified coordinates with specified width and height.

## Example of Usage

Here's an example of how to create and use a `Texture` in a Minecraft mod:

```java
// Creating a texture instance
Texture myTexture = new Texture("path/to/texture.png", 64, 64);

// Setting properties
myTexture.setScale(2);
myTexture.setFrameX(1);
myTexture.setFrameY(0);

// In your render method
Minecraft mc = Minecraft.getMinecraft(this);
myTexture.draw(mc, 100, 100); // Draws the texture at (100, 100)
