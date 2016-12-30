SadConsole provides a GUI system in the [SadConsole.Controls]() library. With the controls library you can display control surfaces, use popup windows and dialogs, even create new controls. This basic functionality is demonstrated in the [StarterProject/CustomConsoles/ControlsTest]() code file.

## ControlConsole
A special console is provided by the library that manages rendering and managing controls. Each control must used with this [SadConsole.Consoles.ControlsConsole]() type.

The ControlsConsole not only hosts the controls, but it also manages input, focus, and state of the controls. Additionally it makes sure that the renderer of the console knows about the controls. This however requires that a special renderer be used, [SadConsole.Consoles.ControlsConsoleRenderer](). The reason we do not use the normal [ConsoleRenderer]() is that each control is its own [TextSurfaces](). The controls are not rendered to the backing TextSurface but instead are rendered after that TextSurface has already been drawn.

>**WARNING**  
>If you do not use a renderer that is or derives from ControlsConsoleRenderer, an exception will be thrown.

## Create and draw a control

The first thing to do to get controls drawn on the screen is to create the console. And like all consoles, you can do this by creating your own custom console that encapsulates all the controls and logic, or use the basic provided console. The code here will get you started using the built in ControlsConsole type.

```csharp
var console = new SadConsole.Consoles.ControlsConsole(80, 25);

SadConsole.Engine.ConsoleRenderStack.Add(console);
```

Now the console has been created and added to the engine. Of course, you can't see it because the background is black. Let's add a simple button control that you can click on.

```csharp
var button1 = new SadConsole.Controls.Button(12);
button1.Position = new Point(2, 2);
button1.Text = "Click me";

console.Add(button1);
```

The `Add` method adds a control to the `Controls` collection of a ControlsConsole. Likewise you can remove a control with the `Remove` method, or use `RemoveAll` to clear all controls from the console.

>**NOTE**  
>A control can only be associated with one parent ControlsConsole. If you add the control to another ControlsConsole, it will be removed from the previous console.

If you run the project you can see the button rendered on the screen. If you try and move your mouse and click on it, nothing happens. Why? By default a ControlsConsole only processes the mouse when it is the **active** console. Let's set this console to active.

```csharp
SadConsole.Engine.ActiveConsole = console;
```

Now when you run the program you can see that the state of the button changes as you move the mouse on top of it or even click it. If you wanted to have a ControlsConsole process the mouse without it being the active console, set the `ProcessMouseWithoutFocus` property of the console to **true**. 

## Working with events

Generally each control has an event of some sort that lets you respond to when something happens between the user and the control, such as when a button is clicked or when a checkbox is unchecked.

To show this, we'll create some code that takes an array of colors, and when the button is clicked, sets the background of the console to a random color.

```csharp
var colors = new Color[] { ColorAnsi.Black, ColorAnsi.Red, ColorAnsi.Green, ColorAnsi.Yellow, ColorAnsi.Blue, ColorAnsi.Magenta, ColorAnsi.Cyan, ColorAnsi.White };
            
button1.Click += (btn, args) => 
{
    console.TextSurface.DefaultBackground = colors[SadConsole.Engine.Random.Next(0, colors.Length)];
    console.Clear();
};
```

## Using multiple controls

Working with multiple controls is just as easy as working with a single control. Create, position, and add the control. Simple as that. You can then hook up events to work between controls. 

Delete the previous code that when you clicked a button a random background color was set. Also, delete the `button1` code and we'll recreate it with some new code. In this example we'll create a label, a button, and an input box. The input box will be where you enter a name, and when you click on the button, a message is printed at the top of the console.

You'll notice the `label1` control is not of a type named something like `Label` but instead is a [SadConsole.Controls.DrawingSurface](). The DrawingSurface is just a TextSurface that is a blank canvas for you to draw on and then position as if it was any other control.

```csharp
var label1 = new SadConsole.Controls.DrawingSurface(20, 1);
label1.Position = new Point(10, 7);
label1.Print(0, 0, "What is your name?");

var input = new SadConsole.Controls.InputBox(14);
input.Position = new Point(10, 8);

var button1 = new SadConsole.Controls.Button(9);
button1.Position = new Point(10, 10);
button1.Text = "Print";

console.Add(input);
console.Add(label1);
console.Add(button1);

button1.Click += (btn, args) =>
{
    console.Print(1, 1, $"Hello {input.Text}, how are you today?");
};
```




