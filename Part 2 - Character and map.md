# Part 2 - Character and map

In this article we'll create objects that represent the player, monsters, and walls. We'll also handle keyboard input to move our player character around the screen. 

##### Tutorial index

- [Part 1 - Create the project](Part-1---Create-a-new-project)
- **Part 2 - Character and map**
- More coming soon...

[Download the source code for this tutorial series](.\SadConsole-RoguelikeTutorial.zip).

## Create an entity

In a lot of text engines like SadConsole where you want to move characters around a console, you get some additional overhead. Normally you print the character on the console. Then when it moves, you erase it, and draw it in the new position. After that, you also have to make sure to restore whatever was under the original spot of the character.

SadConsole can avoid that overhead by using a sort of mini-console. The `SadConsole.GameHelpers.GameObject` type provides a positionable console-like object that can also be animated. This type doesn't have a virtual cursor or some of those other console specific things. The `GameObject` is used when you have a bunch of moving objects that are layered on top of a background.

We'll create a class named `EntityBase` that represents things placed on the map. Right-click on the project file and choose **New** > **Add Folder** and name it `Entities`. Right-click on the new folder and choose **New** > **Class...** and name the class `EntityBase`. In this class we'll inherit from `SadConsole.GameHelpers.GameObject`. This will represent the base class for monsters, the player, things like that.

```csharp
using Microsoft.Xna.Framework;

namespace SadRogue.Entities
{
    public class EntityBase: SadConsole.GameHelpers.GameObject
    {
        public EntityBase(Color foreground, Color background, int glyph) : base()
        {
            Animation = new SadConsole.Surfaces.AnimatedSurface("default", 1, 1);
            var frame = Animation.CreateFrame();
            frame[0].Foreground = foreground;
            frame[0].Background = background;
            frame[0].Glyph = glyph;
        }

        public void MoveBy(Point change)
        {
            Position += change;
        }
    }
}
```

If you noticed, there is a `MoveBy` method on the `EntityBase` class. This will adjust the position of the entity by the amount provided. It will be easy to move something X or Y spaces on the map.

Next, add another class to the `Entities` folder named `Player.cs`. This class will represent the character the player controls in your game.

```csharp
using Microsoft.Xna.Framework;

namespace SadRogue.Entities
{
    class Player : EntityBase
    {
        public Player(): base(Color.Yellow, Color.Black, '@')
        {
        }
    }
}
```

## Create a map

Now that we have a player we can display in the game we need to create a class to hold information about the game map, and a class to display the map.

### Tiles

First we need some things on the map to block the player and test against our movement code, which we will write soon. Go to Visual Studio, right-click on the project and choose **New** > **Add Folder** and name it `MapObjects`. This folder will have the types of tiles placed on the map.

Add a class to that folder named `TileBase.cs` and add this code. This class inherits from `SadConsole.Cell` which is a class that all surfaces use in rendering.

```csharp
using SadConsole;
using Microsoft.Xna.Framework;

namespace SadRogue.MapObjects
{
    class TileBase: Cell
    {
        public bool IsBlockingMove;
        public bool IsBlockingLOS;

        public TileBase(Color foreground, Color background, int glyph) : base(foreground, background, glyph)
        {

        }
    }
}
```

Add two classes to the `MapObjects` folder named `Wall.cs` and `Floor.cs`. These classes inherit from our new `TileBase` class and sets it up with.. well.. wall things.

>**Wall.cs**

```csharp
using Microsoft.Xna.Framework;

namespace SadRogue.MapObjects
{
    class Wall : TileBase
    {
        public Wall() : base(Color.White, Color.Gray, 176)
        {
            IsBlockingLOS = true;
            IsBlockingMove = true;
        }
    }
}
```

>**Floor.cs**

```csharp
using Microsoft.Xna.Framework;

namespace SadRogue.MapObjects
{
    class Floor : TileBase
    {
        public Floor() : base(new Color(25, 25, 25), Color.Black, 46)
        {
            IsBlockingLOS = false;
            IsBlockingMove = false;
        }
    }
}
```

Now that we have tiles, we need a map class to hold them. Create the map data. Add a new class to the root of the project named `Map.cs`.

```csharp
using Microsoft.Xna.Framework;
using SadConsole.Surfaces;

namespace SadRogue
{
    class Map
    {
        public int Width { get; private set; }
        public int Height { get; private set; }

        public Entities.Player Player;

        public List<Entities.EntityBase> Entities;

        public MapObjects.TileBase[] Tiles;

        public BasicSurface Surface;

        public Map(int width, int height)
        {
            Width = width;
            Height = height;

            // Create our tiles for the map
            Tiles = new MapObjects.TileBase[width * height];

            // Fill the map with floors.
            for (int i = 0; i < Tiles.Length; i++)
                Tiles[i] = new MapObjects.Floor();

            // Create the text surface that the console will render, based on our tiles.
            Surface = new BasicSurface(width, height, Tiles, SadConsole.Global.FontDefault, new Rectangle(0, 0, Program.ScreenWidth, Program.ScreenHeight));

            // Set some temp walls
            // y * width + x = index of that x,y combination
            Tiles[5 * width + 5] = new MapObjects.Wall();
            Tiles[2 * width + 5] = new MapObjects.Wall();
            Tiles[10 * width + 29] = new MapObjects.Wall();
            Tiles[17 * width + 44] = new MapObjects.Wall();

            Surface.RenderArea = Surface.RenderArea;

            // Entity container
            Entities = new List<SadRogue.Entities.EntityBase>();

            // Add a player
            Player = new SadRogue.Entities.Player();
            Entities.Add(Player);
        }
    }
}
```

I put in code comments to help explain things but here is some more information. A surface (`BasicSurface` in this case) contains `Cell` types. Each cell has a foreground, background, and glyph that represents the character on screen. What we're doing with the surface is a little unorthodox.

First, since we're using custom `Cell` types, our `TileBase` class), we need to give all of those cells to the surface to begin with. We then set a view area the size of the screen, this is the view port of the map.

Next, we add a few temporary walls. And then we initialize the list of `Entities` and add a `Player` to it.

## The map console

Now that we have a map data structure and some basic information, we will use a `Console` to not only display the map, but handle keyboard input as well.

Create another folder in the project named `Consoles` and add a new class named `Map.cs`. This console will be the visual presenter of the map.

```csharp
using Microsoft.Xna.Framework;
using SadConsole.Surfaces;

namespace SadRogue.Consoles
{
    class MapConsole : SadConsole.Console
    {
        public Map MapData;

        public MapConsole(Map mapData): base(mapData.Surface)
        {
            MapData = mapData;

            foreach (var entity in mapData.Entities)
            {
                // Add each entity as a child object so it can be rendered.
                Children.Add(entity);
            }
        }
    }
}
```

Next we need to add this console to SadConsoles system. Back in **Program.cs**, add a static variable at the top (under `ScreenHeight/Width`) 

```csharp
public static Consoles.MapConsole MapConsole;
```

Replace the code for the `Init` method with this code. We're going to create our console that displays the map, and we'll make sure it gets keyboard input.

```csharp
private static void Init()
{
    // Create the map
    Map mapData = new Map(100, 100);

    // Position the player near the middle of the screen
    mapData.Player.Position = new Point(ScreenWidth / 2, ScreenHeight / 2);

    // Create our map console and add it to SadConsole
    MapConsole = new Consoles.MapConsole(mapData);
    
    SadConsole.Global.CurrentScreen.Children.Add(MapConsole);

    // The map console will now get the keyboard hook triggered
    SadConsole.Global.FocusedConsoles.Set(MapConsole);
}
```

Run the project and you should see something similar to this.

![@ character in a roguelike map](images\part2-basicmap.png)

## Input handling

Only consoles in the stack of `SadConsole.Global.FocusedConsoles` get keyboard input. The code we wrote in the `Program.cs` file does check the state of the keyboard in the `Update(GameTime time)` method, but that is a global hook. While we could use it to check the arrow keys and move the player around, we'll instead learn how to write code for a specific console.

Back in our `Consoles/MapConsole.cs` file, override the `ProcessKeyboard` method and add the following code:

```csharp
public override bool ProcessKeyboard(Keyboard info)
{
    if (info.IsKeyPressed(Microsoft.Xna.Framework.Input.Keys.Left))
        MapData.Player.MoveBy(new Point(-1, 0));

    else if (info.IsKeyPressed(Microsoft.Xna.Framework.Input.Keys.Right))
        MapData.Player.MoveBy(new Point(1, 0));

    if (info.IsKeyPressed(Microsoft.Xna.Framework.Input.Keys.Up))
        MapData.Player.MoveBy(new Point(0, -1));

    else if (info.IsKeyPressed(Microsoft.Xna.Framework.Input.Keys.Down))
        MapData.Player.MoveBy(new Point(0, 1));

    return false;
}
```

If you run the game now, you'll see that you can move the character around with the arrow keys. However, you can walk right on top of the walls. Let's fix that.

Open up the `Entities/EntityBase.cs` file and modify the `MoveBy` method.

```csharp
public void MoveBy(Point change)
{
    var newPosition = Position + change;

    // Check the map if we can move to this new position
    if (Program.MapConsole.MapData.IsTileWalkable(newPosition.X, newPosition.Y))
        Position = newPosition;
}
```

Now the class checks the `MapData` if the tile we want to move to can be walked on or it blocks us. We don't have that method made yet so let's add it now. Open up the `Consoles/MapConsole.cs` file and add the method.

```csharp
public bool IsTileWalkable(int x, int y)
{
    return !Tiles[y * Width + x].IsBlockingMove;
}
```

Now run the game and you'll see that you can no longer walk through the walls.

## Closing thoughts

In this part of the series we built on the last part. We create some map tile objects, a player entity, and a map. We displayed the map through a console and we hooked up input to move our player around.

In the next step of the tutorial we'll handle randomizing and scrolling the map.

[Download the source code for this tutorial](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/SadConsole-RoguelikeTutorial%20-%20Part%201.zip?raw=true)