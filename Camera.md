There are three types of cameras: camera2d, camera3d and raycastcamera. Each comes with its renderer, so you don't have to care about renderers.

## camera2d
graphics/camera2d.lua

### Constructors
camera2d.new() - Returns a new camera2d object.

### Methods
cam:viewport(x, y, width, height[, hires])- Sets the camera viewport to the specified location. If hires is true, it will use teletext characters to fit more pixels in a smaller space (2x3 times larger).

cam:setPosition(x, y) or (vec3) or (vec4) - Sets the position of the camera to the specified location.

cam:setRotation(x, y, z) or (vec3) or (vec4) - Sets the rotation of the camera to the specified rotation.

cam:render(level) - Renders the objects within the specified level in the camera's viewport.

## camera3d
### Constructors
camera3d.new() - Returns a new camera3d object.

### Methods
cam:viewport(x, y, width, height[, hires]) - Sets the camera viewport to the specified location. If hires is true, it will use teletext characters to fit more pixels in a smaller space (2x3 times larger).

cam:perspective(self, fov, ratio, near, far) - Sets the projection matrix to perspective mode. Ratio should be 1 for stretched mode and termWidth / termHeight for normal mode.

cam:setPosition(x, y, z) or (vec3) or (vec4) - Sets the position of the camera to the specified location.

cam:setRotation(x, y, z) or (vec3) or (vec4) - Sets the rotation of the camera to the specified rotation.

cam:render(level) - Renders the objects within the specified level in the camera's viewport.

## raycastcamera
cam:viewport(x, y, width, height[, hires]) - Sets the camera viewport to the specified location. If hires is true, it will use teletext characters to fit more pixels in a smaller space (2x3 times larger).

cam:setPrecision(precision) - Sets the object position precision. The larger the value, the more precise the location of objects, and the more CPU required. 0.25 default.

cam:setWallHeight(height) - Sets the default rendering height for walls. 1 default.

cam:setPosition(x, y, z) or (vec3) or (vec4) - Sets the position of the camera to the specified location.

cam:setRotation(x, y, z) or (vec3) or (vec4) - Sets the rotation of the camera to the specified rotation.

cam:render(level) - Renders the objects within the specified level in the camera's viewport.