A lot of the time you want a border around a console, which is pretty easy to do using the `Box` shape. (See the [2nd article](Roguelike Tutorial Part 2) in the roguelike tutorial series) However, if you want to use typing/virtual cursor or you're printing things that may wrap the next line, this becomes a problem. The text will wrap into the box:

![bordered console](https://github.com/Thraka/SadConsole/blob/gh-pages/images/text-wrap-border-problem.png)

Our border is supposed to be a decoration for the console and not get in the way of the console's normal functions. We can solve this by rendering a second console along with our first.

## What not to do
Adding a second attached console to every console we want to render, just for a border, is a waste of resources, and it creates extra overhead.

1. Whenever we position the console, we need to remember to move the border.
2. If we used a `ConsoleList` with the two consoles in it (normal console and border), we still have problem #1 mentions, and we have additional overhead.
3. We still want to work with the single console and not worry at all about the border.

## The solution
Really, we want to just use a `TextSurface` directly. A console is just a combination of two things, a `TextSurface` and a `TextSurfaceRenderer`. So all we need to do is hook into that process and tell the system to draw a border at position **-1,-1** relative to the console's position, and also have it **+2,+2** in size compared to the console.

Let's create the extra TextSurface in our new `BorderedConsole` class.

```csharp
using SadConsole.Consoles;

namespace RoguelikeGame
{
    class BorderedConsole : SadConsole.Consoles.Console
    {
        TextSurface borderSurface;

        public BorderedConsole(int width, int height) : base(width, height)
        {
            borderSurface = new TextSurface(width + 2, height + 2, base.textSurface.Font);
        }
    }
}
```

Now that the `TextSurface` that will hold our border is created, lets draw a box. To draw on a `TextSurface` we use the `SurfaceEditor`. Add the following code to the constructor.

```csharp
var editor = new SurfaceEditor(borderSurface);
```

Now we have the editing object. SadConsole provides a shape class for making boxes: `SadConsole.Shapes.Box`. Let's create that, and render it to our surface in the constructor.

```csharp
SadConsole.Shapes.Box box = SadConsole.Shapes.Box.GetDefaultBox();
box.Width = borderSurface.Width;
box.Height = borderSurface.Height;
box.Draw(editor);
```

Now our extra `TextSurface` has a box all the way around it. How do we get it to draw along with our console? Overwrite the `Render` method and add a call to render the box after the console has rendered itself. In the `Render` method we can use the existing `Renderer` (which most likely is just the normal `TextSurfaceRenderer`) to render our extra `TextSurface` after the console has rendered.

```csharp
public override void Render()
{
    base.Render();

    Renderer.Render(borderSurface, this.Position - new Microsoft.Xna.Framework.Point(1, 1));
}
```

Now when we move and draw the console, it will look like this:

![bordered console](https://github.com/Thraka/SadConsole/blob/gh-pages/images/text-wrap-border-solution1.png)

>**TIP**
>Don't forget that to adjust your console size and position to account for the border. This means the width and height of your console should be **-2** and your position should be **+1** of whatever normal values you were using.  

Final code

```csharp
using SadConsole.Consoles;

namespace RoguelikeGame
{
    class BorderedConsole : SadConsole.Consoles.Console
    {
        TextSurface borderSurface;

        public BorderedConsole(int width, int height) : base(width, height)
        {
            borderSurface = new TextSurface(width + 2, height + 2, base.textSurface.Font);
            var editor = new SurfaceEditor(borderSurface);

            SadConsole.Shapes.Box box = SadConsole.Shapes.Box.GetDefaultBox();
            box.Width = borderSurface.Width;
            box.Height = borderSurface.Height;
            box.Draw(editor);
        }

        public BorderedConsole(string text, int width, int height) : this(width, height)
        {
            Print(2, 0, text);
        }

        public override void Render()
        {
            base.Render();

            Renderer.Render(borderSurface, this.Position - new Microsoft.Xna.Framework.Point(1, 1));
        }
    }
}
```