The `AnimatedTexture` class extends the `Texture` class to provide functionality for animated textures in the Minecraft client. It manages a series of frames and updates the displayed frame based on a specified animation speed.

## Constructors

- **`AnimatedTexture(int width, int height, int[][] frames, String path)`**: Initializes an animated texture with the specified width, height, and frames, using a default animation speed of 0.5 seconds per frame.
- **`AnimatedTexture(int width, int height, float animSpeed, int[][] frames, String path)`**: Initializes an animated texture with the specified width, height, animation speed, and frames.
- **`AnimatedTexture(int width, int height, int totalTextureSize, float uvScale, int[][] frames, String path)`**: Initializes an animated texture with additional texture properties, using a default animation speed of 0.5 seconds per frame.

## Methods

### Animation Control

- **`startAnimation()`**: Starts the animation.
- **`stopAnimation()`**: Stops the animation.
- **`update()`**: Updates the current frame based on the elapsed time and animation speed. It cycles through the frames if the animation is active.

### Drawing Methods

- **`draw(Minecraft mc, int x, int y)`**: Updates the animation state and draws the current frame at the specified coordinates.
- **`draw(Minecraft mc, int x, int y, int w, int h)`**: Updates the animation state and draws the current frame at the specified coordinates with specified width and height.

## Example of Usage

Here's an example of how to create and use an `AnimatedTexture` in a Minecraft mod:

```java
// Define frames for the animation (each frame is represented by an array of offsets)
int[][] frames = {
    {0, 0},   // Frame 1
    {1, 0},   // Frame 2
    {2, 0},   // Frame 3
};

// Create an animated texture instance
AnimatedTexture animatedTexture = new AnimatedTexture(64, 64, frames, "path/to/animated/texture.png");

// Start the animation
animatedTexture.startAnimation();

// In your render method
Minecraft mc = Minecraft.getMinecraft(this);
animatedTexture.draw(mc, 100, 100); // Draws the animated texture at (100, 100)

// Update the texture in a game loop
animatedTexture.update(); // Call this regularly to update the animation state
