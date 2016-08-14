# Part 4 - Dungeon control

In this series of tutorials we'll look at creating a roguelike while using SadConsole. SadConsole is a .NET library that works with MonoGame to create a tile based game. The focus of SadConsole though is to treat the tile system like a classic terminal or command prompt system.

##### Tutorial index
- [Part 1 - Create our SadConsole project](Roguelike Tutorial Part 1)
- [Part 2 - Doing more with our console](Roguelike Tutorial Part 2)
- [Part 3 - Building the dungeon screen](Roguelike Tutorial Part 3)
- **Part 4**
- [Part 5 - Sight and Field of View](Roguelike Tutorial Part 5)
- More coming soon...

## Get started

In the last part of the tutorial we redesigned the screen to display multiple consoles. Now we'll display an actual map in the main part of the screen and add movement for the player.

## Build a basic dungeon console and player entity

We'll get to using RogueSharp to generate our map soon. But first, let's create our class to represent the game map on the screen. Create a new class in the *Consoles* folder named *DungeonMapConsole.cs*.

Add the following using statements 

```csharp
using SadConsole;
using Microsoft.Xna.Framework;
using SadConsole.Game;
using SadConsole.Consoles;
```

You'll get an error. The `SadConsole.Game` namespace does not exist. We need to add reference to the [SadConsole.GameHelpers]() NuGet library. Add this NuGet package now. If you do not remember how to do that, check [Part 1](Roguelike Tutorial Part 1) and instead search for "sadconsole gamehelpers".

And add the following constructor which will allow us to create the console to fit the screen and fit the bigger map that is behind the scenes.

```csharp
public DungeonMapConsole(int viewWidth, int viewHeight, int mapWidth, int mapHeight): base()
{
    TextSurface.RenderArea = new Rectangle(0, 0, viewWidth, viewHeight);
}
```

Add an entity to the class to represent the player on the screen.

```csharp
GameObject playerEntity;

public GameObject Player { get { return playerEntity; } }
```

In the constructor of the class, setup the entity to show our standard **@** character for the player. The `SadConsole.Game.GameObject` type uses an animation system to render to the screen. First we need to create the animation (which will only have a single frame) and then assign it to our game object.

```csharp
AnimatedTextSurface playerAnimation = new AnimatedTextSurface("default", 1, 1, Engine.DefaultFont);
playerAnimation.CreateFrame();
playerAnimation.CurrentFrame[0].Foreground = Color.Orange;
playerAnimation.CurrentFrame[0].GlyphIndex = '@';

playerEntity = new GameObject(Engine.DefaultFont);
playerEntity.Animation = playerAnimation;

playerEntity.Position = new Point(1, 1);
```

Override the `Render` and `Update` methods of the console and make sure the `playerEntity` is drawn and updated.

```csharp
public override void Render()
{
    base.Render();
    playerEntity.Render();
}
```

```csharp
public override void Update()
{
    base.Update();
    playerEntity.Update();
}
```

### Add the console to the DungeonScreen

In the *Consoles/DungeonScreen.cs* file, replace the declaration of the old `private Console ViewConsole` variable and it's initialization with the following:

**Declaration**

```csharp
public DungeonMapConsole ViewConsole;
```

**Initialization**

```csharp
ViewConsole = new DungeonMapConsole(56, 16, 100, 100);
```

Here we have replaced our random garbage console from the last tutorial with our real dungeon view console which we'll continue to build on. You can run the game now and you'll see your character on the screen.

![preview of console](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/part-4/preview-1.png)


## Movement code

Since the `DungeonScreen` provides the view of the game when the player is travelling around the dungeon, we'll use it to handle the keyboard and move the player. First, set the keyboard as active for the console. This will let the console receive keyboard input. Secondly, only a single console can receive keyboard input in SadConsole.

We have no way to reposition the entity though, so before we write the keyboard handling code, add this to the *DungeonMapConsole* class.

```csharp
public MovePlayerBy(Point amount)
{
    playerEntity.Position = playerEntity.Position + amount;
}
```

Now we have to tell SadConsole that we want our *Consoles/DungeonScreen.cs* console to specifically process keyboard input. Add the following code to the constructor.

```csharp
SadConsole.Engine.ActiveConsole = this;
```

Then, override the `ProcessKeyboard` method to hook into the keyboard events.

```csharp
public override bool ProcessKeyboard(KeyboardInfo info)
{
    return false;
}
```

Now we'll customize this method to control the entity's position. The `KeyboardInfo` object lets you detect that a key *is pressed* (or not) and if a key was *just released*. We'll check the *key down* status to move the player when the user presses a key. Add the following code for the `ProcessKeyboard` method we created above.

```csharp
public override bool ProcessKeyboard(KeyboardInfo info)
{

    if (info.IsKeyDown(Microsoft.Xna.Framework.Input.Keys.Down))
    {
        ViewConsole.MovePlayerBy(new Point(0, 1));
    }
    else if (info.IsKeyDown(Microsoft.Xna.Framework.Input.Keys.Up))
    {
        ViewConsole.MovePlayerBy(new Point(0, -1));
    }

    if (info.IsKeyDown(Microsoft.Xna.Framework.Input.Keys.Right))
    {
        ViewConsole.MovePlayerBy(new Point(1, 0));
    }
    else if (info.IsKeyDown(Microsoft.Xna.Framework.Input.Keys.Left))
    {
        ViewConsole.MovePlayerBy(new Point(-1, 0));
    }

    return false;
}
```

Run the game and move the player around with the cursor keys. Did it work well? No, it didn't. The player moves way too fast and it's hard to get the character to move a single space at a time. Also, the character doesn't stay in the map region. Let's fix that!


## Fix the movement code

First, we'll fix the speed and repeat problem. SadConsole actually tracks the first time a key is pressed and then polls it for repeat, which you can control.

However, they way we currently detect the key press isn't suited for repeat. If we instead use the `info.IsKeyReleased`, we'll only get a `true` result when the key is actually let go which means the user will have to tap-tap-tap the key to move multiple times. Instead, we'll check a collection provided by the keyboard information that let's us detect a polled repeat of the key. The new check we'll use is `info.KeysPressed.Contains(AsciiKey.Get(Microsoft.Xna.Framework.Input.Keys.Left))`.

The `KeysPressed` collection doesn't represent every key currently pressed down, this is handled by the `KeysDown` collection. Instead this collection (managed by SadConsole for you) only includes a key when it's initially pressed and then when it's detected as a repeat press (held down).

```csharp
public override bool ProcessKeyboard(KeyboardInfo info)
{
    if (info.KeysPressed.Contains(AsciiKey.Get(Microsoft.Xna.Framework.Input.Keys.Down)))
    {
        ViewConsole.MovePlayerBy(new Point(0, 1));
    }
    else if (info.KeysPressed.Contains(AsciiKey.Get(Microsoft.Xna.Framework.Input.Keys.Up)))
    {
        ViewConsole.MovePlayerBy(new Point(0, -1));
    }

    if (info.KeysPressed.Contains(AsciiKey.Get(Microsoft.Xna.Framework.Input.Keys.Right)))
    {
        ViewConsole.MovePlayerBy(new Point(1, 0));
    }
    else if (info.KeysPressed.Contains(AsciiKey.Get(Microsoft.Xna.Framework.Input.Keys.Left)))
    {
        ViewConsole.MovePlayerBy(new Point(-1, 0));
    }
            
    return false;
}
```  

Run the code now and you'll see the character move space-by-space, however, there is an initial delay followed by a pretty fast repeat. Which works really well for a command prompt where a person types in characters, not really suitable for the game. We can adjust the first delay and then how often it's repeated. Add this code to the constructor of the *DungeonScreen.cs* class.

```csharp
SadConsole.Engine.Keyboard.RepeatDelay = 0.07f;
SadConsole.Engine.Keyboard.InitialRepeatDelay = 0.1f;
```

Now run it and the character will move the way we expect. Obviously tweak these settings to your liking.

## Keeping the player on the map

>For the following steps we'll be working in the *DungeonMapConsole.cs* class.

Currently the player entity will travel off of the map. We need to detect when the character is going to move out of the view area of the map console, scroll the map, and then reposition the character relative to how the map scrolled.

Let's put some random characters on the map for now so we can see it scrolling. Add this code to the constructor.

Create a new method called `GenerateMap`.

```csharp
private void GenerateMap()
{
    Random random = new Random();

    for (int i = 0; i < mapWidth * mapHeight; i++)
    {
        if (random.NextDouble() < 0.1)
            this[i].GlyphIndex = 22;
    }
}
```

And call it from the constructor.

```csharp
GenerateMap();
```

We'll update the `MovePlayerBy` method to check for the following things:

1. The player is going to move off the map, if so, we'll not actually move the player.
2. If the player moves, we'll scroll the map keeping the player center.
3. Since the position of the player is where they are located on the map, we need to offset it by the `ViewPort`.

```csharp
public void MovePlayerBy(Point amount)
{
    // Get the position the player will be at
    Point newPosition = playerEntity.Position + amount;

    // Check to see if the position is within the map
    if (new Rectangle(0, 0, Width, Height).Contains(newPosition))
    {
        // Move the player
        playerEntity.Position += amount;

        // Scroll the view area to center the player on the screen
        TextSurface.RenderArea = new Rectangle(playerEntity.Position.X - (TextSurface.RenderArea.Width / 2), 
                                                playerEntity.Position.Y - (TextSurface.RenderArea.Height / 2), 
                                                TextSurface.RenderArea.Width, TextSurface.RenderArea.Height);

        // If he view area moved, we'll keep our entity in sync with it.
        playerEntity.PositionOffset = this.Position - TextSurface.RenderArea.Location;
    }
}
```


## Build and display a map using RogueSharp
RogueSharp is a great library for .NET to help create a roguelike game. It provides a lot of common functionality that every roguelike game will need such as map generation, field of view calculations, and dice handling. If you're making a roguelike, you'll benefit from using any part of RogueSharp. As you use more and more of roguesharp you'll want to familiarize yourself with the [documentation](https://bitbucket.org/FaronBracy/roguesharp/wiki/Home).

Install RogueSharp by using NuGet in Visual Studio.

![rogue sharp nuget](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/part-4/nuget.png)

### Generate the map
First we need to create classes to represent the various types of objects displayed on the map. We'll start with two, a floor and a wall. Create a new folder in the solution named `MapObjects` and create two new classes `Floor.cs` and `Wall.cs`. These classes will inherit from the `SadConsole.CellAppearance` type and will be used to easily set the appearance of a tile on the map.

```csharp
using Microsoft.Xna.Framework;
using SadConsole;

namespace RoguelikeGame.MapObjects
{
    public class Floor : CellAppearance
    {
        public Floor() : base(Color.DarkGray, Color.Transparent, 46)
        {

        }
    }
}
```

```csharp
using Microsoft.Xna.Framework;
using SadConsole;

namespace RoguelikeGame.MapObjects
{
    public class Wall : CellAppearance
    {
        public Wall() : base(Color.White, Color.Gray, 176)
        {

        }
    }
}
```

First, we'll need some class-scoped variables for holding map data. Add the following declarations to the *DungeonMapConsole.cs* class.

```csharp
CellAppearance[,] mapData;
RogueSharp.Map rogueMap;
```

Next, replace the code in the `GenerateMap` method with the following steps.

```csharp
private void GenerateMap()
{
    // Create the map
    RogueSharp.MapCreation.IMapCreationStrategy<RogueSharp.Map> mapCreationStrategy 
        = new RogueSharp.MapCreation.RandomRoomsMapCreationStrategy<RogueSharp.Map>(Width, Height, 100, 15, 4);

    rogueMap = RogueSharp.Map.Create(mapCreationStrategy);

    // Create the local cache of map data
    mapData = new CellAppearance[Width, Height];

    // Loop through the map information generated by RogueSharp and create our cached visuals of that data
    foreach (var cell in rogueMap.GetAllCells())
    {
        if (cell.IsWalkable)
        {
            // Our local information about each map square
            mapData[cell.X, cell.Y] = new MapObjects.Floor();

            // Copy the appearance we've defined for Floor or Wall or whatever, to the actual console data that is rendered
            mapData[cell.X, cell.Y].CopyAppearanceTo(this[cell.X, cell.Y]);
        }
        else
        {
            mapData[cell.X, cell.Y] = new MapObjects.Wall();
            mapData[cell.X, cell.Y].CopyAppearanceTo(this[cell.X, cell.Y]);
        }
    }

    RogueSharp.Random.IRandom random = new RogueSharp.Random.DotNetRandom();

    // Position the player somewhere on a walkable square
    while (true)
    {
        int x = random.Next(Width - 1);
        int y = random.Next(Height - 1);
        if (rogueMap.IsWalkable(x, y))
        {
            playerEntity.Position = new Point(x, y);

            // Center the veiw area
            TextSurface.RenderArea = new Rectangle(playerEntity.Position.X - (TextSurface.RenderArea.Width / 2), 
                                                    playerEntity.Position.Y - (TextSurface.RenderArea.Height / 2), 
                                                    TextSurface.RenderArea.Width, TextSurface.RenderArea.Height);

            playerEntity.RenderOffset = this.Position - TextSurface.RenderArea.Location;

            break;
        }
    }
}
```

Next, when the player moves we need to see if the map position allows us to move on to it. Modify the `MovePlayerBy` method and add the a check on the `rogueMap` variable. This will be in addition to checking if the new position the player moves to is within the bounds of the map.

```csharp
public void MovePlayerBy(Point amount)
{
    // Get the position the player will be at
    Point newPosition = playerEntity.Position + amount;

    // Check to see if the position is within the map
    if (new Rectangle(0, 0, Width, Height).Contains(newPosition) 
        && rogueMap.IsWalkable(newPosition.X, newPosition.Y))
    {
        // Move the player
        playerEntity.Position += amount;

        // Scroll the view area to center the player on the screen
        TextSurface.RenderArea = new Rectangle(playerEntity.Position.X - (TextSurface.RenderArea.Width / 2), 
                                                playerEntity.Position.Y - (TextSurface.RenderArea.Height / 2), 
                                                TextSurface.RenderArea.Width, TextSurface.RenderArea.Height);

        // If he view area moved, we'll keep our entity in sync with it.
        playerEntity.RenderOffset = this.Position - TextSurface.RenderArea.Location;
    }
}
```

## Closing thoughts

In this tutorial we created our specialized console to display the dungone. We also handled the player input and kept the player on the screen. Also, we used RogueSharp to generate a map. For now though we didn't use `GameWorld` to track our player information. In the next tutorial (coming soon) we'll add FOV and we'll add some other characters on the map. 

[Download the source code for this tutorial](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/SadConsole-RoguelikeTutorial%20-%20Part%204.zip?raw=true)