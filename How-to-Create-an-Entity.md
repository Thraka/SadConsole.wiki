The `SadConsole.Game.GameObject` type (provided by the [SadConsole.GameHelpers](https://www.nuget.org/packages/SadConsole.GameHelpers/) nuget package) provides a simple way to track text objects. 

Game objects are very similar to consoles, but they have a different focus. Where a console provides features related to typing, mouse handling, and a virtual cursor, the `GameObject` type provides simple animation management. By default, the game object type doesn't do anything with the keyboard or mouse. You can create a derived class though and implement the handlers with your own logic.

# Animation
The game object presents a single animation to the screen when rendered. The `GameObject.Animation` property is the `SadConsole.Consoles.AnimatedTextSurface` type. The animation defines the size of the game object.

## Frames
The animation is used to create individual frames. When you call the `AnimatedTextSurface.CreateFrame` method, you're returned a `SadConsole.Consoles.TextSurfaceBasic` type which represents the surface array of cells. You can modify the cells individually or you can provide that frame to a `SadConsole.Consoles.SurfaceEditor` type for helpful editing methods (SetBackground, Print, SetGlyph, etc).

The total amount of time it takes to play all frames is in seconds and is set on the `AnimatedTextSurface.AnimationDuration` property. 

# Example
The following example demonstrates how to create a basic animation and add it to an game object. The animation is text that moves down the object.

First, declare a variable to hold our game object.
```C#
private SadConsole.Game.GameObject fallingText;
```

Next, initialize the game object, create an animation, attach the animation to the game object, and position the game object.

```C#
fallingText = new SadConsole.Game.GameObject(SadConsole.Engine.DefaultFont);

// Height of 5, one line for each frame
var textAnimation = new SadConsole.Consoles.AnimatedTextSurface("default", 14, 5, SadConsole.Engine.DefaultFont);
var editor = new SadConsole.Consoles.SurfaceEditor(new SadConsole.Consoles.TextSurface(1, 1, SadConsole.Engine.DefaultFont));

for (int line = 0; line < 5; line++)
{
    var frame = textAnimation.CreateFrame();
    editor.TextSurface = frame;
    editor.Fill(Color.Purple, Color.DarkGray, 0, null);
    editor.Print(1, line, "Hello World!");
}

textAnimation.AnimationDuration = 2;
textAnimation.Repeat = true;

textAnimation.Start();

fallingText.Animation = textAnimation;
fallingText.Position = new Point(1, 1);
```

During each update and render pass, you need to call `GameObject.Update` and `GameObject.Render`. You could do this in a derived console that overrides the render and update methods.

```C#
fallingText.Update();
```

and

```C#
fallingText.Render();
```

Next, read through [this](Displaying entities on a console viewarea) tutorial to understand how to draw an entity with a console.