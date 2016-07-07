>**NOTE** This page was written for v2 of SadConsole and has not been reviewed for v3. Most likely things are out of date and incorrect.

Entities provide a simple way to create an animated console. Entities are very similar to consoles, but they have a different focus. Where a console provides features related to typing, mouse handling, and a virtual cursor, the entity type provides simple animation management. By default, the entity type doesn't do anything with the keyboard or mouse. You can create a derived class though and implement the handlers with your own logic.

# Animation
As stated above, the entity type (_SadConsole.Entities.Entity_) provides a way to animate a console. It does this by having many CellSurfaces and changing which is the active (drawn) surface at any given time. The entity type can have many animations added to it, and an animation can have multiple frames.

## Frames
On the animation type (_SadConsole.Entities.Animation_) you can configure the total time for the animation to play, and each frame of the animation. The animation is created with a specific width and height. Then you use the animation type to create a frame (_SadConsole.Entities.Frame_) by  calling the _CreateFrame()_ method on the animation instance.

The frame instance created by the animation is a _CellSurface_ that you draw to. As the animation plays, it changes which is the current frame and therefore when the entity is rendered, the current animation's frame is rendered to the screen. 

# Example
The following example demonstrates how to create a basic animation and add it to an entity. It doesn't draw on the frames though, you would have to do that yourself.

```C#
// Name of animation and the size of the frames (9x9 chosen so that we have a true center cell located at 5,5)
// By using the name of "default" we ensure that this animation is automatically rendered when the entity is.
// An entity always has an animation named "default" and if we used a different name, we would have to set that animation as the current.
Animation movement = new Animation("default", 9, 9);

// Total time of the animation set to one second
movement.AnimationDuration = 1f;

// Set the center of the animation. The animation is rendered on the location of the entity at this location.
movement.Center = new Point(5, 5);

// This creates a frame that matches the dimensions of the animation and automatically adds the frame to the animation collection. 
// Right now the Frame type just inherits from CellSurface and doesn't add anything to it.
Frame frame = movement.CreateFrame();

// Do all your drawing for the frame here

// Create more frames.... draw on frames... once done...
            
// Create the entity that hosts the animation
Entity myObject = new Entity();

// if you are using a different font than the engine default, set it.
//myObject.Font = newFont;

// If you are trying to get this entity to match a cell-resized console, make sure to set the cell size to match that console:
//myObject.CellSize = myConsole.CellSize;

// Add our new animation. Since it's named "default" it will replace the existing auto-created "default" animation
myObject.AddAnimation(movement);
```

Next, read through [this](https://github.com/Thraka/SadConsole/wiki/Displaying-entities-on-a-console-ViewArea) tutorial to understand how to draw an entity with a console.