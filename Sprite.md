# sprite
## Constructors

sprite.new([texture]) - Returns a new sprite object. If specified, will automatically add texture as a component.

## Inherited Methods

sprite:addComponent(component[, type]) - Adds a component to the sprite. If the type is specified, will map the component as it instead of its original type.

sprite:getComponent(type) - Returns the sprite's component of the specified type.

sprite:update(level) - Called when the level updates. Should be modified to make your own game.