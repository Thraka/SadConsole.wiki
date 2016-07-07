>**NOTE** This page was written for v2 of SadConsole and has not been reviewed for v3. Most likely things are out of date and incorrect.

Because of the way the system works, you use tilesets that map to character codes. Therefore, the tileset you use is a set of indexed graphics or, as is the default with SadConsole, a tileset of font characters.

![font sample](https://github.com/Thraka/SadConsole/blob/gh-pages/images/font-sample.png)

Each graphical font has a special config file that tells SadConsole how to read it. Regardless of how the font is configured, it is always used in the same way. The font is broken down into cells which are referenced by index. This works by starting at index 0 for the top-left cell, and moving right, counting up from 0. Once the index reaches the end of the line, it moves to the next line continuing to count.

![font indexing](https://github.com/Thraka/SadConsole/blob/gh-pages/images/how-font-works.png)

This is how you write to the console. The `0` character on the keyboard is character code 48, which also happens to be the index in the font file that character `0` is placed. By default, all of the characters represented in the font file are placed in their matching character index. Character `A` (code 65) is placed at index 65, while character `z` (code 122) is placed at index 122, and so on.

# Change the font of a console

Each `Console` actually uses the `CellData` property as it's source of character and color information. The console uses this information along with the the `Font` property. The `Font` property determines how each character is supposed to look. After you've loaded a font, you can easily use that font with any console.

Create a new console (10x10) which automatically uses the font assigned to the `SadConsole.Engine.DefaultFont` property. 

```csharp
var myConsole = new SadConsole.Consoles.Console(10, 10);
```

Load a new font.

```csharp
SadConsole.Font font;

using (var stream = System.IO.File.OpenRead("Fonts/Cheepicus12.font"))
    font = SadConsole.Serializer.Deserialize<SadConsole.Font>(stream);
```

Set the console to the new font.

```csharp
myConsole.Font = font;
```
