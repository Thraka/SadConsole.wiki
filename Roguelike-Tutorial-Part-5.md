# Part 5 - Sight and Field of View

In this series of tutorials we'll look at creating a roguelike while using SadConsole. SadConsole is a .NET library that works with MonoGame to create a tile based game. The focus of SadConsole though is to treat the tile system like a classic terminal or command prompt system.

##### Tutorial index
- [Part 1 - Create our SadConsole project](Roguelike Tutorial Part 1)
- [Part 2 - Doing more with our console](Roguelike Tutorial Part 2)
- [Part 3 - Building the dungeon screen](Roguelike Tutorial Part 3)
- [Part 4 - Dungeon control](Roguelike Tutorial Part 4)
- **Part 5**
- More coming soon...

## Get started

Now that we have a map and movement for the player, we need to implement sight so that we can only show things that are visible to the player. This way, they will be exploring the map.

## Update our map tile class

Our *Floor.cs* and *Wall.cs* files need to be updated. We're going to use a base class so that we share code between all tile types but can customize the tile based on what it represents.

Add a new code file to your project named *MapObjects\\MapObjectBase.cs*

```csharp
using Microsoft.Xna.Framework;
using SadConsole;
using SadConsole.Effects;

namespace RoguelikeGame.MapObjects
{
    public abstract class MapObjectBase
    {
        public CellAppearance Appearance { get; set; }
        public ICellEffect EffectSeen { get; set; }
        public ICellEffect EffectHidden { get; set; }

        public MapObjectBase(Color foreground, Color background, int character)
        {
            Appearance = new CellAppearance(foreground, background, character);

            EffectSeen = new Recolor()
            {
                Foreground = Color.LightGray * 0.3f,
                Background = Color.LightGray * 0.3f,
                DoForeground = true,
                DoBackground = true,
                CloneOnApply = false
            };

            EffectHidden = new Recolor()
            {
                Foreground = Color.Black,
                Background = Color.Black,
                DoForeground = true,
                DoBackground = true,
                CloneOnApply = false
            };
        }

        public virtual void RenderToCell(SadConsole.Cell sadConsoleCell, bool isFov, bool isExplored)
        {
            // We'll add this code later
        }


        public virtual void RemoveCellFromView(SadConsole.Cell sadConsoleCell)
        {
            // We'll add this code later
        }
    }
}
```

### Apply cell effects

We're going to use effects to alter the way a cell looks in SadConsole. What we're going to do is make any tile that hasn't been seen completely black, and any time that has been seen but is out of view, darker than normal. Obviously, any tile we can see will be fully lit.

Effects in SadConsole are an easy way to apply changes to a cell and remove them later. Our code above creates two effects named `EffectSeen` and `EffectHidden`. These are a simple recolor effect which just applies a new color to the cell. When we remove the effect from the cell, it goes back to its original look.

First, let's add the code for `RemoveCellFromView`. This method will be called when it leaves our field of view, typically, it's the default style of a map tile after it's been discovered.

1. Check if an effect is assigned to the cell, if so, make sure it de-applies (undo) itself.
2. Set the seen effect to the cell.

```csharp
public virtual void RemoveCellFromView(SadConsole.Cell sadConsoleCell)
{
    // Clear out the old effect if there was one
    if (sadConsoleCell.Effect != null)
    {
        sadConsoleCell.Effect.Clear(sadConsoleCell);
        sadConsoleCell.Effect = null;
    }

    sadConsoleCell.Effect = EffectSeen;
    sadConsoleCell.Effect.Apply(sadConsoleCell);
}
```

Done! Next we'll have the code for `RenderToCell` which is a little different. This code checks to see if the cell has been explored or not, and if not, keeps it hidden. If the cell is considered in the current FOV, all effects are removed so that the cell looks normal.

1. Copy the normal look of this map tile to the cell.
2. Check if an effect is assigned to the cell, if so, make sure it de-applies (undo) itself.
3. If the cell is in view, don't do anything, the cell continues to look normal.
4. If the cell is **not** in view and is explored, apply the `EffectSeen` to the cell.
5. If the cell is **not** in view and has **not** been explored, apply the `EffectHidden` to the cell.

```csharp
public virtual void RenderToCell(SadConsole.Cell sadConsoleCell, bool isFov, bool isExplored)
{
    Appearance.CopyAppearanceTo(sadConsoleCell);

    // Clear out the old effect if there was one
    if (sadConsoleCell.Effect != null)
    {
        sadConsoleCell.Effect.Clear(sadConsoleCell);
        sadConsoleCell.Effect = null;
    }
            
    if (isFov)
    {
        // Do nothing if it's in view, it's a normal colored square
        // You could do something later like check how far the cell is from the player and tint it
    }
    else if (isExplored)
    {
        sadConsoleCell.Effect = EffectSeen;
        sadConsoleCell.Effect.Apply(sadConsoleCell);
    }
    else
    {
        sadConsoleCell.Effect = EffectHidden;
        sadConsoleCell.Effect.Apply(sadConsoleCell);
    }
}
``` 


### Implementing the new tile base class

Modify *Floor.cs* and *Wall.cs* to use the new base class:

**Floor.cs**
```csharp
using Microsoft.Xna.Framework;

namespace RoguelikeGame.MapObjects
{
    public class Floor : MapObjectBase
    {
        public Floor() : base(Color.DarkGray, Color.Transparent, 46)
        {
        }
    }
}

```

**Wall.cs**
```csharp
using Microsoft.Xna.Framework;

namespace RoguelikeGame.MapObjects
{
    public class Wall : MapObjectBase
    {
        public Wall() : base(Color.White, Color.Gray, 176)
        {
        }
    }
}
```


## Use the new tile system in our dungeon

Now we need to update the map generation code that used these tile classes. This is in *Consoles\DungeonMapConsole.cs*.

First, change out the type of the `mapData` variable, and add a new local variable to the class. We're converting the old `mapData` type from `CellAppearance` to `MapObjects.MapObjectBase`.

```csharp
MapObjects.MapObjectBase[,] mapData;
RogueSharp.FieldOfView rogueFOV;
IReadOnlyCollection<RogueSharp.Cell> previousFOV = new List<RogueSharp.Cell>();
```

>**TIP**  
>The `IReadOnlyCollection` class is in the `System.Collections.Generic` namespace.


Second, in the **GenerateMap** method change the following parts.

1. At the start, under `rogueMap = RogueSharp.Map.Create(mapCreationStrategy)`, add

    ```csharp
    rogueFOV = new RogueSharp.FieldOfView(rogueMap);
    mapData = new MapObjects.MapObjectBase[CellData.Width, CellData.Height];
    ```
    
2. Change the `foreach (var cell in rogueMap.GetAllCells())` block to match this 

    ```csharp
    foreach (var cell in rogueMap.GetAllCells())
    {
        if (cell.IsWalkable)
        {
            // Our local information about each map square
            mapData[cell.X, cell.Y] = new MapObjects.Floor();

            // Copy the appearance we've defined for Floor or Wall or whatever, to the actual console data that is rendered
            mapData[cell.X, cell.Y].RenderToCell(this[cell.X, cell.Y], false, false);
        }
        else
        {
            rogueMap.SetCellProperties(cell.X, cell.Y, false, false);
            mapData[cell.X, cell.Y] = new MapObjects.Wall();
            mapData[cell.X, cell.Y].RenderToCell(this[cell.X, cell.Y], false, false);

            // We're a wall, so we block LOS
            rogueMap.SetCellProperties(cell.X, cell.Y, false, cell.IsWalkable);
        }
    }
    ```
    
3. Finally, in the code at the bottom where we find an open square for the player to start (the `while (true)` portion), add a call to `MovePlayerBy`  before the `break`:

    ```csharp
    playerEntity.RenderOffset = this.Position - TextSurface.RenderArea.Location;

    // Trigger the FOV calculations for this spot
    MovePlayerBy(new Point(0, 0));

    break;
    ```

    We're adding this call (which is not going to move the player at all) this will end up triggering our FOV calculations.

 
## Create FOV calculations

RogueSharp provides a way to calculate the FOV given a location and radius. It takes into account what RogueSharp knows about the current map.

We'll be working in the `MovePlayerBy` method and we'll add our FOV calcualtions. Inside the `if` statement of this method, after the `playerEntity.PositionOffset = this.Position - ViewArea.Location;` line, add the following code.

```csharp
// Erase status on old FOV
foreach (var cell in previousFOV)
    mapData[cell.X, cell.Y].RemoveCellFromView(this[cell.X, cell.Y]);

// Calculate the new FOV
previousFOV = rogueFOV.ComputeFov(playerEntity.Position.X, playerEntity.Position.Y, 10, true);

// Set status on new FOV
foreach (var cell in previousFOV)
{
    rogueMap.SetCellProperties(cell.X, cell.Y, cell.IsTransparent, cell.IsWalkable, true);
    mapData[cell.X, cell.Y].RenderToCell(this[cell.X, cell.Y], true, rogueMap.GetCell(cell.X, cell.Y).IsExplored);
}
```

RogueSharp keeps map state within it's map class. The class knows about each tile on the map and has a flag for if the tile should be considered visible. Knowing this, let's examine what this code does.

1. We erase all state about the old FOV tiles. We consider them explored, but not in view.

2. The call to `rogueMap.ComputeFov` tells the map to figure out which tiles are in view, based on a given location, and how far from that location we can see.

4. With our list of tiles, we tell the RogueSharp map that we consider these tiles as explored (seen, by using the `SetCellProperties` call) and then we call `RenderToCell` on our map data. This applies the appropriate effect to the cell based on its state.

Now when we run the game, we get the view we would normally expect.

![fov sample](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/part-5/fov-test.gif) 


## Closing thoughts

In this tutorial we used more of RogueSharp to calculate the LOS of our player. We enhanced the map tile data with visual states depending on if the tile was in sight, had been explored, or has never been seen.

In the next tutorial we'll add a basic monster type that will randomly walk around the map. 

[Download the source code for this tutorial](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/SadConsole-RoguelikeTutorial%20-%20Part%205.zip?raw=true)