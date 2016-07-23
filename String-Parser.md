When you use the `SurfaceEditor` (or a `Console`) and print, the string is sent through a parser allowing you to add special commands. For example, you can use commands to change the foreground or background or adjust the mirroring settings. You can also [create your own](#create-a-command) commands.

## Commands

SadConsole provides 3 out of the box commands.

| Command   | Format                                                     | Description                          |
| --------- | ---------------------------------------------------------- | ------------------------------------ |
| r,recolor | `[c:r f|b:rgb|rgba|named color|default[:count]]`           | Recolor the foreground or background |
| m,mirror  | `[c:r 0|1|2|None|FlipHorizontally|FlipVertically[:count]]` | Set SpriteEffect (mirroring)         |
| u,undo    | `[c:undo [count:f|b|g|e|m|a]]`                             | Remove the last command              |
| b,blink   | `[c:b [count:speed]]`                                      | Blinks a set of characters           | 

A command is built with this string format: `[c:{command} {parameters}]`

`[c:` starts the command sequence. The sequence ends when `]` is encountered. If the command is invalid for some reason it will not be processed and will show up in the resulting string. Some commands have optional or mandatory parameters. There is a space character between the **command** and the **parameters**.


#### Recolor
Syntax: `[c:r|recolor f|b:rgb|rgba|named color|default[:count]]`

| Parameter Position | Optional | Description |
| ------------------ | -------- | ----------- |
| 1                  | False    | Picks color area.<br>f = foreground<br>b = background |
| 2                  | False    | Chooses the color to use.<br>rgb = red,green,blue as a byte value.<br>rgba = red,green,blue,alpha as a byte value.<br>name = a named color from the MonoGame Color type.<br>default = use the default color of the surface.
| 3                  | True     | Amount of characters to affect. If omitted, goes on indefinitely. | 

If you use the *rgb* or *rgba* color values, you can use `x` in place of any color channel to skip it and use the existing color channel on the surface.

Examples

| String             | Description                 |
| ------------------ | --------------------------- |
| `[c:r f:blue]`     | Sets the foreground to blue |
| `[c:r f:x,200,x]`  | Sets the foreground green channel to 200, and does not change red and blue |
| `[c:r b:yellow:5]` | Sets the background to yellow for 5 characters |


#### Mirror
Syntax: `[c:r 0|1|2|None|FlipHorizontally|FlipVertically[:count]]`

| Parameter Position | Optional | Description |
| ------------------ | -------- | ----------- |
| 1                  | False    | Mirror type<br>0 or None = Do not mirror<br>1 or FlipHorizontally = Mirror horizontal<br>2 or FlipVertically = Mirror vertical |
| 2                  | True     | Amount of characters to affect. If omitted, goes on indefinitely. | 

Examples

| String                 | Description                 |
| ---------------------- | --------------------------- |
| `[c:m 0]`              | Sets the mirror to None.     |
| `[c:m FlipVertically]` | Sets the mirror to vertical. |
| `[c:m 2]`              | Sets the mirror to vertical. |
| `[c:m 1:3]`            | Sets the mirror to horizontal for 3 characters. |

#### Undo
Syntax: `[c:undo [count:f|b|g|e|m|a]]`

| Parameter Position | Optional | Description |
| ------------------ | -------- | ----------- |
| 1                  | True     | Count of items to undo. |
| 2                  | False*   | <br>f = undo foreground<br>b = undo background<br>g = undo glyph<br>e = undo cell effect<br>m = undo mirror<br>a = undo previous item (default when parameter 1 is omitted) |

*Parameter 2 is required if parameter 1 is provided.

Examples

| String       | Description                 |
| -----------  | --------------------------- |
| `[c:u]`      | Remove the last command, no matter the type.     |
| `[c:u 2:f]`  | Removes the last two foreground commands. |
| `[c:u 99:a]` | Most likely will remove every command. |

#### Undo
Syntax: `[c:b [count:speed]`

| Parameter Position | Optional | Description |
| ------------------ | -------- | ----------- |
| 1                  | True     | Count of glyphs to blink. |
| 2                  | False*   | Speed of the blink. Default is 0.35 in seconds. |

*Parameter 2 is required if parameter 1 is provided.

Examples

| String         | Description                 |
| -----------    | --------------------------- |
| `[c:b]`        | Blinks the rest of the string.     |
| `[c:b 2:0.35]` | Blinks the next two characters at the default speed. |

## Create a command

To add your own string parsing commands, you need to create a method to figure out which command to load, and then load that command. When the command parser processes a command, it will send the command string to the custom processor first. If a command is not returned (meaning you don't have a command for that string) the built in commands will be processed. This lets you do two things:

1. Create your own command
2. Override the built in commands

The `SadConsole.ColoredString.CustomProcessor` static property is a `Func` you hook to process commands. The signature looks like this:

```csharp
ParseCommandBase CustomParseCommand(string command, string parameters, ColoredGlyph[] glyphString,
                                    ITextSurface surface, SurfaceEditor editor, ParseCommandStacks commandStacks)
{
    return null;
}
```

**NOTE:** The surface that is passed to the method may be null. When null, this means that the string is being built outside of the print statement. 

With the parser method declared, you can create a new command type based on the `SadConsole.StringParser.ParseCommandBase` type. This has one important method, **Build**. The **Build** takes in a colored glyph and transforms it.

The `SadConsole.StringParser.CommandType` property must be set on the new command otherwise it won't be processed. There are 6 different types of valid commands.

| Type         | Description |
| ------------ | ---------- |
| Foreground   | Command is added to the foreground stack of commands. |
| Background   | Command is added to the background stack of commands. |
| Glyph        | Command is added to the glyph stack of commands. |
| SpriteEffect | Command is added to the SpriteEffect (mirror) stack of commands. |
| Effect       | Command is added to the cell effect stack of commands. |
| PureCommand  | Command is not added or has it's `build` method called. It is only loaded and can manipulate things. The **Undo** command behaves like this|


```csharp
class ParseCommandRetext : ParseCommandBase
{
    public ParseCommandRetext()
    {
        CommandType = ProcessType.Glyph; // If you dont set the type, the command will not be processed
    }

    public override void Build(ref ColoredGlyph glyphState, ColoredGlyph[] glyphString, int surfaceIndex,
                               ITextSurface surface, SurfaceEditor editor, ref int stringIndex, string processedString, ParseCommandStacks commandStack)
    {
        glyphState.Glyph = 'D';
    }
}
```

This command doesn't take any parameters (we'll add that in a bit) and we still need to add it to the custom parser. Update the customer parser method.

```csharp
ParseCommandBase CustomParseCommand(string command, string parameters, ColoredGlyph[] glyphString,
                                    ITextSurface surface, SurfaceEditor editor, ParseCommandStacks commandStacks)
{
    switch (command)
    {
        case "t":
            return new ParseCommandRetext();
        default:
            return null; ;
    }
}
```

We can trigger that command by sending a string through the print function: `console.Print(2, 2, "my text is all [c:t]characters")`

### Command parameters

It's easy to add parameters for the command. It all comes down to (sometimes painful) string manipulation. This code modifies the retext command to require a character parameter and optional count.

```csharp
class ParseCommandRetext : ParseCommandBase
{
    public int Counter;
    public char Glyph;

    public ParseCommandRetext(string parameters)
    {
        string[] parts = parameters.Split(new char[] { ':' }, 2);

        // Count and glyph type provided
        if (parts.Length == 2)
            Counter = int.Parse(parts[1]);
        else
            Counter = -1;

        // Get character
        Glyph = parts[0][0];

        // No exceptions, set the type
        CommandType = CommandTypes.Glyph;
    }

    public override void Build(ref ColoredGlyph glyphState, ColoredGlyph[] glyphString, int surfaceIndex,
                               ITextSurface surface, SurfaceEditor editor, ref int stringIndex, string processedString, ParseCommandStacks commandStack)
    {
        glyphState.Glyph = Glyph;

        if (Counter != -1)
        {
            Counter--;

            if (Counter == 0)
                commandStack.RemoveSafe(this);
        }
    }
}
```

Now we can trigger this with the print function: `console.Print(2, 2, "my text is all [c:t D:5]characters")`

## Examples

- Set foreground to Color.Blue and background to Color.Yellow  
`"Normal [c:r f:Blue][c:r b:Yellow]And colored"`
- Set foreground to RGBA and background to RGBA  
`"Normal [c:r f:0,0,255,255][c:r b:255,255,0,255]and colored"`
- Set foreground to RGB and background to RGB. Alpha 255 assumed  
`"Normal [c:r f:0,0,255][c:r b:255,255,0]and colored"`
- Maintain color channels but change green  
`"Normal [c:r f:r,100,b,a][c:r b:r,255,g,a]and [c:s 1]mirrored"`
- Remove last two commands  
`"Normal [c:r f:0,0,255][c:r b:255,255,0]and colored[c:undo][c:undo] more text"`
- Set foreground and background to default colors for surface  
`"Normal and colored[c:r f:default]background not set yet[c:r b:default] now it is"`
