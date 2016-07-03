# texture
## Constructors

texture.new([width, height, pixels]) - Returns a new texture object with the specified width, height and pixels.

texture.loadFile(path) - Loads a texture from a paintutils image. Currently broken.

texture.load(data) - Loads a texture from a string. The string must be a paintutils image. Currently broken.

## Methods

texture:getWidth() - Returns the width if the texture.

texture:getHeight() - Returns the height of the texture.

texture:getPixel(x, y) - Returns the pixel in the specified position. Nil if position is out of bounds.

texture:setPixel(x, y, color) - Sets the pixel in the specified position to color.