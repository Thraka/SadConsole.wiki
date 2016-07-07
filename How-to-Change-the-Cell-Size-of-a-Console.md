>**NOTE** This page was written for v2 of SadConsole and has not been reviewed for v3. Most likely things are out of date and incorrect.

A console uses a collection of rectangles which determines the position and size of each cell when rendering. Normally, when you set the `Console.Font` property to a font the collection of rendering rectangles is recalculated and the `Console.CellSize` property is changed to match the Font. 

You can change the rendering size of each cell by setting the `Console.CellSize` property to a new point representing the width and height of the cell.

>**Warning**  
If you set the `Console.Font` property after you have resized the console cells, the cell size will reset.

```csharp
// Create a console
Console console1 = new Console(80, 25);

// Set the font. This happens by default, this is only shown as an example.
console1.Font = SadConsole.Engine.DefaultFont;

// Change the cell size of the console. This example uses the size of the font and divides it by two.
console1.CellSize = new Point(SadConsole.Engine.DefaultFont.CellWidth / 2, SadConsole.Engine.DefaultFont.CellHeight / 2);
```
