Cursor.Print is treated as a terminal cursor, which prints according to _its own current foreground and background color_ and not necessarily the data fed into the method.

For instance, feed a ColoredString into Cursor.Print like so:
```
ColoredString stat;
stat = new ColoredString($"Name", Color.Blue, Color.Green, Microsoft.Xna.Framework.Graphics.SpriteEffects.None);
_statConsole.Cursor.Print(stat + "\r\n");
```

This code will _not_ write a (foreground:Blue, background:Green) Name to the screen. Name will be printed using whatever foreground and background color _stateConsole.Cursor is currently set to.

To change this behaviour, you must set `Cursor.PrintOnlyCharacterData = true` _before_ using Cursor.Print.