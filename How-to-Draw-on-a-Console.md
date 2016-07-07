>**NOTE** This page was written for v2 of SadConsole and has not been reviewed for v3. Most likely things are out of date and incorrect.

Really, you don't draw to a console. The console object only lets you render and use the keyboard/mouse. All drawing is done on a CellSurface object, which the Console has access to through the Console.CellData property.

The CellSurface is broken up into multiple cells, all arranged in a grid. Each cell can change its foreground and background color, and the character it is currently showing. The CellSurface provides many helpful methods for changing each cell. Here are some examples:

##### Base Code
The code in this topic assumes that you are using a CellSurface instance through a Console.CellData property like so:
```C#
SadConsole.Consoles.Console console = new Console(100, 100);
console.CellData. // More code here...
```

#### Color
The foreground or the background of a cell can be colored. When the background is colored, it fills the entire cell with that color. When the foreground is colored, it changes the color of the character being displayed in that cell.

##### Foreground
You can set or get the foreground color of a cell by using its x, y coordinates and the SetForeground or GetForeground method.
```C#
console.CellData.SetForeground(10, 10, Microsoft.Xna.Framework.Color.Blue);
// - or -
var color1 = console.CellData.GetForeground(10, 10);
```

##### Background
You can set or get the background color of a cell by using its x, y coordinates and the SetBackground or GetBackground method.
```C#
console.CellData.SetBackground(10, 10, Microsoft.Xna.Framework.Color.Blue);
// - or -
var color1 = console.CellData.GetBackground(10, 10);
```

#### Character
The character displayed on a cell is changed by calling the SetCharacter method. It works much the same as working with the color does. You can get or set the character in a cell. The overloads for the SetCharacter method also allow you to provide foreground and background colors if you want.

###### Set/Get a character using int
```C#
// Set the character at 41,22 to index 1 on the font sheet, a smiley face.
console.CellData.SetCharacter(41, 22, 1);
// - or -
int character = console.CellData.GetCharacter(41, 22);
```
###### Set a character using System.Char
```C#
char character = 'B';
console.CellData.SetCharacter(41, 22, character);
```
###### Set a character with a foreground color
```C#
console.CellData.SetCharacter(41, 22, 13, Color.Purple);
```
###### Set a character with a foreground and background color
```C#
console.CellData.SetCharacter(41, 22, 13, Color.Purple, Color.Green);
```

#### Working with strings
Setting the character cell-by-cell is not very efficient when you have a string you want to print. The cell surface provides a way to print an entire string.
```C#
console.CellData.Print(2, 0, "This will be printed at 2,0");
```

Additionally, you can stuff the cell data characters into a string, by using an x,y location, and a length of string you want. For example, the previous code example printed a string at 2,0 that was 27 characters long, to pull that string back out into a variable, you would use:
```C#
string text = console.CellData.GetString(2, 0, 27);
```