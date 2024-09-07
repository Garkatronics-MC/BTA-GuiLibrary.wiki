# Texture Class

The `Texture` class represents a texture used in rendering, encapsulating details such as the texture's path, dimensions, offsets, and scaling.

## Key Features

- **Path**: The file path of the texture.
  
- **Dimensions**: Provides the width and height of the texture, taking scaling into account.

- **Offsets**: Allows setting and retrieving of offset values for positioning within the texture.

- **Scaling**: Supports scaling of the texture dimensions.

## Methods

- **`String getPath()`**  
  Returns the file path of the texture.

- **`int getWidth()`**  
  Returns the width of the texture, adjusted by the scale factor.

- **`int getHeight()`**  
  Returns the height of the texture, adjusted by the scale factor.

- **`int getOffsetY()`**  
  Returns the vertical offset, scaled by the texture's height.

- **`void setOffsetY(int offsetY)`**  
  Sets the vertical offset.

- **`int getOffsetX()`**  
  Returns the horizontal offset, scaled by the texture's width.

- **`void setOffsetX(int offsetX)`**  
  Sets the horizontal offset.

- **`int getScale()`**  
  Returns the scaling factor.

- **`void setScale(int scale)`**  
  Sets the scaling factor.
