Because a console already supports the idea of a [render area](Displaying-gameobjects-on-a-console-viewarea.md#use-a-render-area), you can combine it with a scroll bar to control what is shown on the render area. These two items would effectively create a user controlled scrolling console. You could have this be a map that the user scrolls, or you can use this in a more "console" traditional sense where the user scrolls up/down to see the history of the console.

This article will show how to create a scrollable-history console.

## The parts

We're using two parts to make this happen, a normal console, and a controls console. The controls console provides us a container for our scroll bar, which `SadConsole.Controls` types must be hosted in. The controls console handles mouse input and rendering for controls.

The second part is the normal console that you want to scroll. The easiest way to do this is to use a **SadConsole.ConsoleContainer**. A console container is a shell that behaves like a console but doesn't have any real console features behind it. You're supposed to forward those things to a child console. 

Here are a few things this console will define:

1. The width/height of the console.
2. The buffer height of the console (the scrolling area).
3. The controls console.
4. The scroll bar control.
5. Tracks how much of the back buffer we've used.

```csharp
class ScrollingConsole: SadConsole.ConsoleContainer
{
    SadConsole.Console mainConsole;
    SadConsole.ControlsConsole controlsContainer;
    SadConsole.Controls.ScrollBar scrollBar;

    int scrollingCounter;

    public ScrollingConsole(int width, int height, int bufferHeight)
    {
        controlsContainer = new ControlsConsole(1, height);

        mainConsole = new Console(width - 1, bufferHeight);
        mainConsole.TextSurface.RenderArea = new Rectangle(0, 0, width - 1, height);
        mainConsole.VirtualCursor.IsVisible = true;

        scrollBar = SadConsole.Controls.ScrollBar.Create(System.Windows.Controls.Orientation.Vertical, height);
        scrollBar.IsEnabled = false;
        scrollBar.ValueChanged += ScrollBar_ValueChanged;

        controlsContainer.Add(scrollBar);
        controlsContainer.Position = new Point(1 + mainConsole.TextSurface.Width, Position.Y);

        Children.Add(mainConsole);
        Children.Add(controlsContainer);

        scrollingCounter = 0;
    }

    private void ScrollBar_ValueChanged(object sender, EventArgs e)
    {
        // Do our scroll according to where the scroll bar value is
        mainConsole.TextSurface.RenderArea = new Rectangle(0, scrollBar.Value, mainConsole.TextSurface.Width, mainConsole.TextSurface.RenderArea.Height);
    }

}
```

The code above does a few things. First it creates the main console that will be scrolled, setting the view area and height buffer. Then it creates the scroll bar and a controls console to hold it. 

## Advanced console handling
Next, we need to wrap input handling. The keyboard is passed on the main console, while the mouse is passed on to the scroll bar.

```csharp
class ScrollingConsole: SadConsole.Consoles.Console
{
    ...

    public override bool ProcessKeyboard(Keyboard state)
    {
        // Send keyboard inptut to the main console
        return mainConsole.ProcessKeyboard(state);
    }

    public override bool ProcessMouse(MouseConsoleState state)
    {
        // Check the scroll bar for mouse info first. If mouse not handled by scroll bar, then..

        // Create a mouse state based on the controlsContainer
        if (!controlsContainer.ProcessMouse(new MouseConsoleState(controlsContainer, state.Mouse)))
        {
            // Process this console normally.
            return mainConsole.ProcessMouse(state);
        }

        // If we get here, then the mouse was over the scroll bar.
        re
}
```

Next we need to add the scroll logic to our update method. This will track how much of the buffer has been used and apply it to the scroll bar.

```csharp
class ScrollingConsole: SadConsole.Consoles.Console
{
    ...

    public override void Update(TimeSpan delta)
    {
        base.Update(delta);

        // If we detect that this console has shifted the data up for any reason (like the virtual cursor reached the
        // bottom of the entire text surface, OR we reached the bottom of the render area, we need to adjust the 
        // scroll bar and follow the cursor
        if (mainConsole.TimesShiftedUp != 0 | mainConsole.VirtualCursor.Position.Y >= mainConsole.TextSurface.RenderArea.Height + scrollingCounter)
        {
            // Once the buffer has finally been filled enough to need scrolling, turn on the scroll bar
            scrollBar.IsEnabled = true;

            // Make sure we've never scrolled the entire size of the buffer
            if (scrollingCounter < mainConsole.TextSurface.Height - mainConsole.TextSurface.RenderArea.Height)
                // Record how much we've scrolled to enable how far back the bar can see
                scrollingCounter += mainConsole.TimesShiftedUp != 0 ? mainConsole.TimesShiftedUp : 1;

            scrollBar.Maximum = (mainConsole.TextSurface.Height + scrollingCounter) - mainConsole.TextSurface.Height;

            // This will follow the cursor since we move the render area in the event.
            scrollBar.Value = scrollingCounter;

            // Reset the shift amount.
            mainConsole.TimesShiftedUp = 0;
        }
    }

}
```

And that's it. The console now has the ability to scroll the designated height buffer. Here is the code to the entire class.

```csharp
class ScrollingConsole : SadConsole.ConsoleContainer
{
    SadConsole.Console mainConsole;
    SadConsole.ControlsConsole controlsContainer;
    SadConsole.Controls.ScrollBar scrollBar;

    int scrollingCounter;

    public ScrollingConsole(int width, int height, int bufferHeight)
    {
        controlsContainer = new ControlsConsole(1, height);

        mainConsole = new Console(width - 1, bufferHeight);
        mainConsole.TextSurface.RenderArea = new Rectangle(0, 0, width - 1, height);
        mainConsole.VirtualCursor.IsVisible = true;

        scrollBar = SadConsole.Controls.ScrollBar.Create(System.Windows.Controls.Orientation.Vertical, height);
        scrollBar.IsEnabled = false;
        scrollBar.ValueChanged += ScrollBar_ValueChanged;

        controlsContainer.Add(scrollBar);
        controlsContainer.Position = new Point(1 + mainConsole.TextSurface.Width, Position.Y);

        Children.Add(mainConsole);
        Children.Add(controlsContainer);

        scrollingCounter = 0;
    }

    private void ScrollBar_ValueChanged(object sender, EventArgs e)
    {
        // Do our scroll according to where the scroll bar value is
        mainConsole.TextSurface.RenderArea = new Rectangle(0, scrollBar.Value, mainConsole.TextSurface.Width, mainConsole.TextSurface.RenderArea.Height);
    }

    public override void Update(TimeSpan delta)
    {
        base.Update(delta);

        // If we detect that this console has shifted the data up for any reason (like the virtual cursor reached the
        // bottom of the entire text surface, OR we reached the bottom of the render area, we need to adjust the 
        // scroll bar and follow the cursor
        if (mainConsole.TimesShiftedUp != 0 | mainConsole.VirtualCursor.Position.Y >= mainConsole.TextSurface.RenderArea.Height + scrollingCounter)
        {
            // Once the buffer has finally been filled enough to need scrolling, turn on the scroll bar
            scrollBar.IsEnabled = true;

            // Make sure we've never scrolled the entire size of the buffer
            if (scrollingCounter < mainConsole.TextSurface.Height - mainConsole.TextSurface.RenderArea.Height)
                // Record how much we've scrolled to enable how far back the bar can see
                scrollingCounter += mainConsole.TimesShiftedUp != 0 ? mainConsole.TimesShiftedUp : 1;

            scrollBar.Maximum = (mainConsole.TextSurface.Height + scrollingCounter) - mainConsole.TextSurface.Height;

            // This will follow the cursor since we move the render area in the event.
            scrollBar.Value = scrollingCounter;

            // Reset the shift amount.
            mainConsole.TimesShiftedUp = 0;
        }
    }

    public override bool ProcessKeyboard(Keyboard state)
    {
        // Send keyboard inptut to the main console
        return mainConsole.ProcessKeyboard(state);
    }

    public override bool ProcessMouse(MouseConsoleState state)
    {
        // Check the scroll bar for mouse info first. If mouse not handled by scroll bar, then..

        // Create a mouse state based on the controlsContainer
        if (!controlsContainer.ProcessMouse(new MouseConsoleState(controlsContainer, state.Mouse)))
        {
            // Process this console normally.
            return mainConsole.ProcessMouse(state);
        }

        // If we get here, then the mouse was over the scroll bar.
        return true;
    }
}
```