>**NOTE** This page was written for v2 of SadConsole and has not been reviewed for v3. Most likely things are out of date and incorrect.

The `ViewArea` property on a `Console` allows you to only display a small section of the console. This way you can have a giant console that is bigger than the game window and allows you to scroll around. This is very useful for a console that represents the map or play area.

Here is an example (click on the screenshot) of a console with a bunch of random characters and colors. The console is 1000x1000 but the view area is only 80x24 and it can be scrolled.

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
Entities are powerful because they represent independent animated consoles. Even though many of the entities I use in my games are not animated, I still use entities when I want to position characters independently of the console, for example a smiley face character that moves around.

*Hey, if my entity is not going to be animated, why would I want to use this instead of a console?* Good question. The reason is that if you move characters around on the console, you need to remember what was in their previous position.

Think of it like this. If you print a character at `(20, 30)` to represent the player and then the player presses the left-arrow key, you need to move the character left by one cell. You do this by printing the character at `(19, 30)`. However the old location `(20, 30)` still has a character there. Now you need to **erase** the old location so it is blank. Let's say in this case your player is currently walking through a forest of green and yellow tiles, you'll need to remember what was there prior to the character and restore it instead of **erase** it.

Entities help solve this problem because you position them physically on the screen instead of physically on an individual console.

##### Problems
A problem however arrives when your console is not located at (0, 0) or you're using a view port. You need to track the rendering position of the entity along with where he's supposed to appear in the game world which is represented by your console.

For example, if you position your console on the screen at (5, 5) this makes the left-most (0, 0) cell of the console draw there. If your entity is positioned at (1, 1) the entity will not appear on the console because remember, the entity position represents where on the **screen** it is located.

###### Example
```csharp
var console = new Console(10, 5);
console.CanUseKeyboard = true;
console.Position = new Point(5, 3);
console.CellData.Fill(Color.Purple, Color.DarkGray, 250, null);

var entity = new SadConsole.Entities.Entity();
entity.Animations[0].Frames[0].SetCharacter(0, 0, 1);
entity.Animations[0].Frames[0].SetForeground(0, 0, Color.GreenYellow);
entity.Animations[0].Frames[0].SetBackground(0, 0, Color.Transparent);
entity.Position = new Point(1, 1);
entity.Update();

// Note, you need to call `entity.Render` after the console has been rendered
```

![bad entity position](https://raw.githubusercontent.com/Thraka/SadConsole/gh-pages/images/entity-position-bad.png)

To fix this the entity has a property called `PositionOffset` which offsets the cell on the screen where the entity would be rendered. To sync any entity's position with a console use this code:

```csharp
entity.PositionOffset = console.Position - console.ViewArea.Location;
```

![good entity position](https://raw.githubusercontent.com/Thraka/SadConsole/gh-pages/images/entity-position-good.png)

If you're using `ViewArea` on your console, you need to check and makes sure that the entity is actually located within the view of the console so that it doesn't appear outside of the render area. Set the entity `IsVisible` to hide entities that are outside of what you're showing the user. Obviously if your console is exactly the same size of the view area you don't really have to worry about this.

```csharp
entity.IsVisible = console.ViewArea.Contains(entity.Position);
```