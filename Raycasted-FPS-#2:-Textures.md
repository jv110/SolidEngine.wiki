Last episode, we added an object to a level and rendered it with a raycast camera, but the sprite doesn't have a texture!

You can add one in two ways: in the construction or by doing `sp:addComponent(tex, "texture")`.
Of course, we're going the construction way.
Here I'm going to add a wall texture from The Legend of Zelda, which is saved as a GIF file at "textures/wall.gif", inside the source folder.
However, it'd be quite bad to load it at runtime.
So, I'm going to teach you something legendary. A trick that will change your lives.
Prepare:

```
texture.fromGIF([[
@include textures/wall.gif
]])
```

That's right. I just loaded it at compile time. With an @include command. Best trick ever, huh?
I'd also recommend putting everything in a database, like so:
```
texture.wall = texture.fromGIF([[
@include textures/wall.gif
]])
```


Now let's change the constructor of the sprite to add the texture:
```
local sp = sprite.new(texture.wall)
```

Let's load the game up to check it out!
You can't see anything, though the screen is painted with a different color.
Why?
Oh, because the sprite is right up on your face, of course!
Let's move it up a bit:
```
local sp = sprite.new(texture.wall)
sp.pos.y = 5
```

You should now be able to see the wall clearly.

In the next episode we'll add controls. Collision's for later!