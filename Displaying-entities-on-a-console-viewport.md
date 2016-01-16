**IN PROGRESS**

The `ViewArea` property on a `Console` allows you to only display a small section of the console. This way you can have a giant console that is bigger than the game window and allows you to scroll around.

Here is an example (video) of a console with a bunch of random characters and colors. The console is 1000x1000 but the view area is only 80x24

[![scrolling console](https://raw.githubusercontent.com/Thraka/SadConsole/gh-pages/images/scrolling-example.png)](http://imgur.com/r7R7VA2)

### Use a view area
By default the view area is the same size of the console and no optimizations are made. Once you set the `ViewPort` property to something custom, optimizations take affect for rendering.

```csharp
var myConsole = new SadConsole.Consoles.Console(100,100);
myConsole.ViewArea = new Microsoft.Xna.Framework.Rectangle(20, 25, 30, 30);
```

In the example above even though the console is created to be **100 x 100** on the screen it will only render a **30 x 30** area on the physical screen.

##### Reset the view area
Reset the view area by simply setting the `ViewArea` property to null. This will make the view area match the size of the console.

```csharp
myConsole.ViewArea = null;
```

### Entities
Entities are powerful because they represent animated consoles. Even though many of the entities I use in my game are not animated, I use entities when I want to position characters independently of the console. While the engine generally handles the drawing of a console, you usually tell an entity to be drawn. 