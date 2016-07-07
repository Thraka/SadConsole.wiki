>**NOTE** This page was written for v2 of SadConsole and has not been reviewed for v3. Most likely things are out of date and incorrect.

# Part 3 - Building the dungeon screen

In this series of tutorials we'll look at creating a roguelike while using SadConsole. SadConsole is a .NET library that works with MonoGame to create a tile based game. The focus of SadConsole though is to treat the tile system like a classic terminal or command prompt system.

##### Tutorial index
- [Part 1 - Create our SadConsole project](Roguelike Tutorial Part 1)
- [Part 2 - Doing more with our console](Roguelike Tutorial Part 2)
- **Part 3**
- [Part 4 - Dungeon control](Roguelike Tutorial Part 4)
- [Part 5 - Sight and Field of View](Roguelike Tutorial Part 5)
- More coming soon...

## Building the dungeon screen

In the last part of the tutorial we learned how to create a custom console, display multiple consoles, and position them. In this part we'll create our own console that represents the entire view the player has when they are exploring our dungeon.

### Fix up the code

The bordered console class we previously created isn't really useful at this point so delete it. Also, delete the initialization code we wrote that displays the three bordered consoles. Instead of placing a bunch of individual consoles around the screen, we'll group them up into a `ConsoleList` so we can easily show or hide them all.

>**What is the `ConsoleList`**  
A console list is a standard `List<IConsole>` wrapped with the `IConsole` interface. This lets you easily group a bunch of consoles together and use the entire group for rendering and input handling. Child consoles are also associated with the parent `ConsoleList`.

In our solution, create a new *Consoles* folder and add these three code files:

| File name                 | What will it do? |
| ------------------------- | ---------------- |
| CharacterStatusPanel.cs   | Display the status of the character. (right side of the screen) |
| MessagesConsole.cs        | Display messages to the user. (bottom of the screen) |
| DungeonScreen.cs          | Groups all of the other consoles together. |

## Character status panel

In the *CharacterStatusPanel.cs* code file, inherit from `SadConsole.Consoles.Console` and create a constructor that handles width and height. We want to draw a line down the left side of the console because we're going to place this on the right side of the screen.

```csharp
public CharacterStatusPanel(int width, int height): base(width, height)
{
    // Draw the side bar
    SadConsole.Shapes.Line line = new SadConsole.Shapes.Line();
    line.EndingLocation = new Point(0, height - 1);
    line.CellAppearance.CharacterIndex = 179;
    line.UseEndingCell = false;
    line.UseStartingCell = false;
    line.Draw(CellData);
}
```

Create three fields for: 

1. The players name.
2. The health of the player.
3. The maximum health of the player.

```csharp
private string characterName;
private int health;
private int maxHealth;
```

Create a method named `RedrawPanel` which will handle drawing the information about the character to the console. In this code sample I use the `SadConsole.ColoredString` class. Normally when you print to the console, you use the `Print` method which takes a string of text, and allows you to also set the foreground and background of that text. However, this can cause problems with your code when you print multiple strings of different colors to look like one long string of text.

You normally have to print *text-a* and then count how big *text-a* was, and print *text-b* (with different color settings) where *text-a* ended. `ColoredString` really helps with this problem. You can turn any `string` into a `ColoredString` (providing the color information) and then easily concatenate all of the colored strings into a single colored string object to be printed. 

We'll use that for displaying the player's health while we use a normal string for the player's name.

```csharp
private void RedrawPanel()
{
    CellData.Print(2, 2, characterName);

    // Create a colored string that looks like 52/500
    SadConsole.ColoredString healthStatus = health.ToString().CreateColored(Color.LightGreen, Color.Black, null) +
                                            "/".CreateColored(Color.White, Color.Black, null) +
                                            maxHealth.ToString().CreateColored(Color.DarkGreen, Color.Black, null);
            
    // Align the string to the right side of the console
    CellData.Print(CellData.Width - 2 - healthStatus.ToString().Length, 2, healthStatus);
}
```

> **TIP**  
Add `using Microsoft.Xna.Framework;` to the code file to bring in access to the `Color` class. 

Expose the `characterName`, `health`, and `maxHealth` variables through a property. These properties only need to suppor `set` as the console itself isn't the "source of truth" for the character information. Our console only represents the visual aspect of those things. In `set`, call our new `RedrawPanel` method so that the console is updated anytime we change information about the character.

```csharp
public string CharacterName
{
    set { characterName = value; RedrawPanel(); }
}

public int Health
{
    set { health = value; RedrawPanel(); }
}

public int MaxHealth
{
    set { maxHealth = value; RedrawPanel(); }
}
``` 


## Messages console to inform the player

In the *MessagesConsole.cs* code file, inherit from `SadConsole.Consoles.Console` and create a constructor that handles width and height just like *CharacterStatusPanel.cs*. 

This console is pretty simple. We just want to let the game talk to our player through this console. Add two new methods named `PrintMessage`. One takes a `string` for the message and the other takes a `ColoredString`.

This method is going to control the `VirtualCursor` that every `Console` automatically has. This cursor allows us to use the console like a traditional terminal. We can move the cursor, tell it to go to the next line, move it left or right, go the start of the line, print text, things like that.

To make sure our latest message is always on the top of the console, we'll leave the cursor located at (0,0). Instead, we'll shift all of the console data down which creates a blank line at the top. Then we'll print our text and return the cursor to the start of the line.

```csharp
public void PrintMessage(string text)
{
    CellData.ShiftRowsDown(1);
    VirtualCursor.Print(text).CarriageReturn();
}

public void PrintMessage(ColoredString text)
{
    CellData.ShiftRowsDown(1);
    VirtualCursor.Print(text).CarriageReturn();
}
```

That's it. We're not adding anything else right now. Potentially we could add some checks to see if the amount of string information is going to be bigger than the console and print out a "-- more --" prompt or something. We'll probably do that in a future tutorial, but for now this will work just fine.

**Why don't we have a border and header for this console?**  
Because we're going to do that in the *DungeonScreen.cs* file. Because we made the message console scroll, and we used the `VirtualCursor`, having a header printed directly on the console would require us to make sure that every time we scrolled or wrote to the console, we accounted for the space the header takes up, even printing it again. Instead we'll handle the header differently below.

## DungeonScreen.cs console list

As I said before, the *DungeonScreen.cs* console is actually going to be a `SadConsole.Consoles.ConsoleList` type so we can manage all of the consoles on the screen through one class.

Start by importing the proper namespaces.

```csharp
using Microsoft.Xna.Framework;
using SadConsole.Consoles;
using System;
using Console = SadConsole.Consoles.Console;
```

Why do we have `using Console = SadConsole.Consoles.Console;`? Because the `System` namespace has a `Console` class which causes a conflict with SadConsole. By telling the compiler we want the `Console` type to always resolve to the `SadConsole.Consoles.Console` type we fix that problem and now the `SadConsole.Consoles` namespace can be imported with no conflicts.

Declare the class with a blank constructor for now:

```csharp
class DungeonScreen: ConsoleList
{
    public DungeonScreen()
    {
    }
}
```

Create variables to hold instances of our two new console types we created plus a standard `Console` we'll use to draw the dungeon on.

```csharp
public Console ViewConsole;
public CharacterStatusPanel StatsConsole;
public MessagesConsole MessageConsole;
```

Also, create a new variable of the `CellsRenderer` type. This is the base class of the `Console` type and handles all the drawing of the cell data to the screen. We're going to use this as the header to the messages console. Once we've printed to it, we'll never have to worry about reprinting. We would have to worry about this if we did the header directly on the messages console.

```csharp
private CellsRenderer messageHeaderConsole;
```

The reason why we created this as a `CellsRenderer` is because we'll never change anything about this console, we're not going to interact with it via input or the mouse, ever, no matter what. And, we don't need any `VirtualCursor` support. But, by using this type we must handle rendering the cells ourself. We'll do that later.

Our class structure should look like this:

```csharp
namespace RoguelikeGame.Consoles
{
    class DungeonScreen: ConsoleList
    {
        public Console ViewConsole;
        public CharacterStatusPanel StatsConsole;
        public MessagesConsole MessageConsole;

        private CellsRenderer messageHeaderConsole;

        public DungeonScreen()
        {
            ...
```

Now comes the fun part: creating and positioning all of the elements that make up our screen. In our constructor, create the instances to our variables, and position them on the screen. We're still using an *80 x 24* screen like the previous tutorial. However, the only difference in placement and size of our console will be with the message console because we're rendering the header separately.

```csharp
public DungeonScreen()
{
    StatsConsole = new CharacterStatusPanel(24, 18);
    ViewConsole = new Console(56, 18);
    ViewConsole.FillWithRandomGarbage(); // Temporary so we can see where the console is on the screen
    MessageConsole = new MessagesConsole(80, 6);

    // Setup the message header to be as wide as the screen but only 1 character high
    messageHeaderConsole = new CellsRenderer(
                                new SadConsole.CellSurface(80, 1), 
                                new Microsoft.Xna.Framework.Graphics.SpriteBatch(SadConsole.Engine.Device));
            
    // Draw the line for the header
    messageHeaderConsole.CellData.Fill(Color.White, Color.Black, 196, null);
    messageHeaderConsole.CellData.SetCharacter(56, 0, 193); // This makes the border match the character console's left-edge border

    // Print the header text
    messageHeaderConsole.CellData.Print(2, 0, " Messages ");


    // Move the rest of the consoles into position (ViewConsole is already in position at 0,0)
    StatsConsole.Position = new Point(56, 0);
    MessageConsole.Position = new Point(0, 18);
    messageHeaderConsole.Position = new Point(0, 17);

    // Add all consoles to this console list.
    Add(StatsConsole);
    Add(ViewConsole);
    Add(MessageConsole);

    // Placeholder stuff for the stats screen
    StatsConsole.CharacterName = "Hydorn";
    StatsConsole.MaxHealth = 200;
    StatsConsole.Health = 100;
}
```

Probably the only thing slightly new for you is the `Add(console)` calls. The `Add` method is part of a few management methods provided by the `ConsoleList`. You can add/remove

The last step for this console list is to render the messages console header cells. Do this by overriding the `OnRender` method and:

1. Render the existing consoles through the base class.
2. Render our `CellsRenderer` directly.

```csharp
public override void Render()
{
    // Render all the consoles we added
    base.Render();

    // Render our special non-console to the screen
    messageHeaderConsole.Render();
}
```

## The finishing touches

The last thing we're going to do is create a class to hold the game world information and provide access to the consoles we use throughout the game. Create a new code class named *GameWorld.cs* at the root of the project. This is going to be a static class.

For now, our new class is pretty simple. We'll add access to the `DungeonScreen` and we'll initialize it and send a message to it so we can see it on the screen.

```csharp
namespace RoguelikeGame
{
    static class GameWorld
    {
        public static Consoles.DungeonScreen DungeonScreen;

        /// <summary>
        /// Called one time to initiate everything. Assumes SadConsole has been setup and is ready to go.
        /// </summary>
        public static void Start()
        {
            DungeonScreen = new Consoles.DungeonScreen();
            SadConsole.Engine.ConsoleRenderStack.Add(DungeonScreen);
            DungeonScreen.MessageConsole.PrintMessage("Welcome to THE GAME...");
            
        }
    }
}
```

Back in *MyGame.cs* we already cleared out the init code that created consoles. But now, we need to call our `GameWorld.Start` method which sets everything up. Now the init code should do all the normal things (font loading, window sizing, etc) but now calls that start method.

```csharp
// included for context...
int width = 80;
int height = 24;

SadConsole.Engine.DefaultFont.ResizeGraphicsDeviceManager(graphics, width, height, 0, 0);

// Our new init code is all in here for the game world
GameWorld.Start();
```

![nuget preview](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/part-3/finished-screen.png)


## Closing thoughts

In this tutorial we grouped multiple consoles together with a `ConsoleList`. We also used the `CellRenderer` to just draw some characters on the screen without the extra overhead of the `Console` type. 

Another important thing we did was start the `GameWorld` class to hold all of the game state information. In the [next step](Roguelike Tutorial Part 4) of the tutorial we'll start building map data and rendering it to the screen.

[Download the source code for this tutorial](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/SadConsole-RoguelikeTutorial%20-%20Part%203.zip?raw=true)