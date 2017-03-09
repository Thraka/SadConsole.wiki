A lot of the time you want a border around a console, which is pretty easy to do using the `Box` shape. (See the [2nd article](Roguelike Tutorial Part 2) in the roguelike tutorial series) However, if you want to use typing/virtual cursor or you're printing things that may wrap the next line, this becomes a problem. The text will wrap into the box border:

![bordered console](https://github.com/Thraka/SadConsole/blob/gh-pages/images/text-wrap-border-problem.png)

Our border is supposed to be a decoration for the console and not get in the way of the console's normal functions. We can solve this by rendering a second console along with our first.

## First way
The first way we can solve this problem is by rendering a second `BasicSurface` whenever our console draws. A normal console is just a combination of two things, a `BasicSurface` and a `SurfaceRenderer`. So all we need to do is hook into the draw process and tell the system to draw a border at position **-1,-1** relative to the console's position, and also have it **+2,+2** in size compared to the console.

Let's create the extra `BasicSurface` in our new `BorderedConsole` class.

```csharp
using SadConsole.Consoles;

namespace RoguelikeGame
{
    class BorderedConsole : SadConsole.Console
    {
        SadConsole.Surfaces.BasicSurface borderSurface;

        public BorderedConsole(int width, int height) : base(width, height)
        {
            Print(0, 0, "This is a bunch of text data where we can see that there is a border around it");

            borderSurface = new SadConsole.Surfaces.BasicSurface(width + 2, height + 2, base.textSurface.Font);
        }
    }
}
```

Now that the `BasicSurface` that will hold our border is created, lets draw a box. To draw on a `BasicSurface` we use the `SurfaceEditor`. Add the following code below the creation of the **borderSurface**.

```csharp
var editor = new SadConsole.Surfaces.SurfaceEditor(borderSurface);
```

This line creates creates a `SurfaceEditor` instance which we can use to change the surface. SadConsole provides a shape class for making boxes: `SadConsole.Shapes.Box`. Let's create that, and use the editor instance to draw on the surface.

```csharp
SadConsole.Shapes.Box box = SadConsole.Shapes.Box.GetDefaultBox();
box.Width = borderSurface.Width;
box.Height = borderSurface.Height;
box.Draw(editor);

base.Renderer.Render(borderSurface);
```

Now our extra `BasicSurface` has a box all the way around it. You notice that `base.Renderer.Render` line? This actually draws the surface, not the screen though, to memory. Each **Surface** has a `LastRenderResult` property that represents the last drawn state, which is a cached texture. When a **Renderer** goes to draw a surface, it checks for a `Surface.IsDirty` flag. If that flag is `true`, then the `LastRenderResult` is redrawn with the latest state of the console. This way, even if you call `Render` multiple times, though the surface has not actually changed, CPU/GPU time is not wasted.

How do we get our border to the screen though? Overwrite the `Draw` method and add code that will draw the border surface to the screen before the main console is drawn. In the `Draw` method we use a **DrawCall**. A **DrawCall** is part of the core drawing system. SadConsole gathers all drawing calls each frame and then renders them (eventually) to the screen. We need to tell SadConsole we want to draw our cached surface to the screen.

```csharp
public override void Draw(TimeSpan delta)
{
    // Draw our border to the screen
    Global.DrawCalls.Add(new DrawCallSurface(borderSurface, this.relativePosition - new Point(1), UsePixelPositioning));

    // Draw the main console to the screen
    base.Draw(delta);
}
```

Now when we move and draw the console, it will look similar like this:

![bordered console](https://github.com/Thraka/SadConsole/blob/gh-pages/images/text-wrap-border-solution1.png)

>**TIP**
>Don't forget that to adjust your console size and position to account for the border. This means the width and height of your console should be **-2** compared to the border, and your position should be **+1** of whatever normal values you were using.  

Final code

```csharp
using SadConsole.Consoles;

namespace RoguelikeGame
{
    class BorderedConsole : SadConsole.Console
    {
        SadConsole.Surfaces.BasicSurface borderSurface;

        public BorderedConsole(int width, int height) : base(width, height)
        {
            Print(0, 0, "This is a bunch of text data where we can see that there is a border around it");

            borderSurface = new SadConsole.Surfaces.BasicSurface(width + 2, height + 2, base.textSurface.Font);

            var editor = new SadConsole.Surfaces.SurfaceEditor(borderSurface);

            SadConsole.Shapes.Box box = SadConsole.Shapes.Box.GetDefaultBox();
            box.Width = borderSurface.Width;
            box.Height = borderSurface.Height;
            box.Draw(editor);

            base.Renderer.Render(borderSurface);
        }

        public override void Draw(TimeSpan delta)
        {
            // Draw our border to the screen
            Global.DrawCalls.Add(new DrawCallSurface(borderSurface, this.relativePosition - new Point(1), UsePixelPositioning));

            // Draw the main console to the screen
            base.Draw(delta);
        }
    }
}
```

## Second way

TODO using a ConsoleContainer