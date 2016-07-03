# gameobject
## Constructors

gameobject.new() - Creates a new gameobject.

## Methods

gameobject:addComponent(component[, type]) - Adds a component to the gameobject. If the type is specified, will map the component as it instead of its original type.

gameobject:getComponent(type) - Returns the gameobject's component of the specified type.

gameobject:update(level) - Called when the level updates. Should be modified to make your own game.