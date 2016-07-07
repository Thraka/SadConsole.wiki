>**NOTE** This page was written for v2 of SadConsole and has not been reviewed for v3. Most likely things are out of date and incorrect.

A console that you use in your program can be created in three ways:

1. Creating a new instance of the default console class.
2. Loading a previously saved console.
3. Creating a new derived console class.

As always, before a console can be displayed, it must be added to the **SadConsole.Engine.ConsoleRenderStack** console list.

#### Using the default console class
When you create a **SadConsole.Consoles.Console** class instance, you are getting all of the basic functionality by default. However, the console will be blank, and you will need to configure it piece-by-piece. This means that you will have to print all of the things you want on the console every time you create it. This may work well for prototyping a design of some sort, but it doesn't really give you anything reusable.

The following example shows the basic steps to create a console that has some text on it.
```C#
Console defaultConsole = new Console(80, 25);
defaultConsole.VirtualCursor.IsVisible = true;
defaultConsole.CanUseKeyboard = true;
defaultConsole.CellData.Print(0, 0, "WELCOME TO THE CONSOLE - PLEASE BEGIN TYPING");
defaultConsole.VirtualCursor.Position = new Point(0, 2);
```

#### Loading a previously saved console
Saving and loading a console on the Windows platform is pretty simple. With only two lines of code, you can load and save your console. This lets you either design a console by hand, or through the SadConsole editor. The benefit of this is that you only have to design your console once, and then you can load it into multiple console instances, or just a single console instance.

The following code demonstrates how to load an entire console from a file.
```C#
Console defaultConsole;

using (var stream = System.IO.File.OpenRead("mysavedconsole.console"))
    defaultConsole = SadConsole.Serializer.Deserialize<Console>(stream);
```

Since the console and the cell data that the console renders are separate, this allows you to save and load a **CellSurface** individually. You can have multiple sets of cell data and show them at will on any console. Your console can still be loaded from file, which will save its default settings such as allowing keyboard input.

This example loads a console and the cell data from a file separately.
```C#
Console defaultConsole;

using (var stream = System.IO.File.OpenRead("mysavedconsole.console"))
    defaultConsole = SadConsole.Serializer.Deserialize<Console>(stream);

using (var stream = System.IO.File.OpenRead("savedcelldata.cells"))
    defaultConsole.CellData = SadConsole.Serializer.Deserialize<CellSurface>(stream);
```

#### Creating a new console type
If you want to create a console that is consistently created the same every time it is instantiated, you should create a newly derived type. You can hard code size, behavior settings, or even the look of the console.

This example creates a console that has a border applied to it.

###### Derived Class
```C#
namespace StarterProject.CustomConsoles
{
    using System;
    using SadConsole;
    using SadConsole.Consoles;
    using Console = SadConsole.Consoles.Console;
    using Microsoft.Xna.Framework;

    class BorderedConsole: Console
    {
        public BorderedConsole(int width, int height)
            : base(width, height)
        {
            // Get the default box shape definition. Defines which characters to use for the box.
            SadConsole.Shapes.Box box = SadConsole.Shapes.Box.GetDefaultBox();

            // Customize the box
            box.Foreground = Color.Blue;
            box.BorderBackground = Color.White;
            box.FillColor = Color.White;
            box.Fill = true;
            box.Width = width;
            box.Height = height;
            
            // Draw the box shape onto the CellSurface that this console is displaying.
            box.Draw(this.CellData);
        }

    }
}
```

###### Class Usage
```C#
BorderedConsole console = new BorderedConsole(80, 25);
SadConsole.Engine.ConsoleRenderStack.Add(console);
```