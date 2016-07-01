Here's the basic structure needed for a game:

```
@include game.lua

game = {
  inputmanagers = {
    
  },
  
  fps = 20,
  
  init = function(self)
    
  end,
  
  update = function(self)
    
  end,
  
  render = function(self)
    
  end
}

rungame(game)
```

As you can see, it has an input manager list, maximum FPS and init, update and render functions, then it runs the game.

Of course, though, that doesn't do anything. Let's start off by adding a level:
```
local lvl = level.new()
...
```
Now let's add a sprite and add it to the level:
```
...
local sp = sprite.new()
lvl:addObject(sp)
...
```

Now, we just need to render those. Let's add a hi-res raycastcamera, initialize it and render our level with it:
```
...
local cam = raycastcamera.new()
...
init = function(self)
  local termWidth, termHeight = term.getSize()
  cam:viewport(1, 1, termWidth * 2, termHeight * 3, true)
end,
...
render = function(self)
  cam:render(lvl)
end
```
If we run that, we get...

Uh oh, nothing. That's because the sprite doesn't have a texture!
That's for the next episode.

NOTE: Add variables to the beginning of the script, since there's nothing after that anyway. And don't forget the includes!