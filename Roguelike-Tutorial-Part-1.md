>**NOTE** This page was written for v2 of SadConsole and has not been reviewed for v3. Most likely things are out of date and incorrect.

# Part 1 - Create our SadConsole project

In this series of tutorials we'll look at creating a roguelike while using SadConsole. SadConsole is a .NET library that works with MonoGame to create a tile based game. The focus of SadConsole though is to treat the tile system like a classic terminal or command prompt system.

##### Tutorial index
- **Part 1**
- [Part 2 - Doing more with our console](Roguelike Tutorial Part 2)
- [Part 3 - Building the dungeon screen](Roguelike Tutorial Part 3)
- [Part 4 - Dungeon control](Roguelike Tutorial Part 4)
- [Part 5 - Sight and Field of View](Roguelike Tutorial Part 5)
- More coming soon...

## Create the SadConsole project
You need to create a new blank .NET project in [Visual Studio](https://www.visualstudio.com/products/visual-studio-community-vs). You can use C# or VB.NET and probably any other .NET compatible language. This tutorial will use C#.

1. Create a new Empty Project (of your language choice)
    This creates a project that has little-to-no references on external libraries and doesn't create a default code file.

2. Right-click on the project that was created and click **Manage NuGet Packages...**

3. Click **Browse** and then type in `sadconsole` into the search box.

4. Select and install the `Core` library. This will also install the required MonoGame package for your project.

    ![nuget preview](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/part-1/part-1-nuget.png)
    
    >**NOTE**  
    >You can close the NuGet SadConsole Starter page that pops up, we're going to do all of the steps described by the starter page here.

5. Right-click on the project in the **Solution Explorer** and choose **Properties**.

6. Change your assembly name and default namespace to something more friendly. For example, I'm going to choose **RoguelikeGame** for both.

7. Change the Output type from **Console Application** to **Windows Application**.

8. Save the project.

9. Right-click on the project and click **Add** > **Class...**

10. Name the class *Program.cs* and click **Add**.

11. Replace the generated `Program` class (not the generated namespace though) with the following:

    ```csharp
    public static class Program
    {
        [STAThread]
        static void Main()
        {
            
        }
    }
    ```

    >**NOTE**  
    >The namespace for the class should be what you entered in step 6.

12. Save *Program.cs* and go back to the project properties window (step 5).

13. Click the **Startup object** dropdown and choose your program class.

    ![project program](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/part-1/project-program.png) 

14. Save the project.

15. Compile.
  
## Create the game class for MonoGame

With an empty project that you can now compile and run (does nothing but start and stop) you are ready to hook into MonoGame and then SadConsole. MonoGame provides a Game class that represents the entry point for your game. In general, a game consists of an update loop and a render loop, both of which are methods on your game class. While you can call the update and render methods for SadConsole from your game class directly, SadConsole provides a specific MonoGame component that will be used in these tutorials.

1. Add another class named *MyGame.cs* to your project.

2. Add the following namespace references

    ```csharp
    using Microsoft.Xna.Framework;
    ```
    
3. In the class constructor, initialize MonoGame by creating an instance of the `GraphicsDeviceManager`. Here is what the class looks like:

    ```csharp
    using Microsoft.Xna.Framework;

    namespace RoguelikeGame
    {
        class MyGame: Game
        {
            GraphicsDeviceManager graphics;
            
            public MyGame()
            {
                graphics = new GraphicsDeviceManager(this);
            }
        }
    }
    ```
    
4. Now add the SadConsole component in the constructor too.

    ```csharp
    graphics = new GraphicsDeviceManager(this);

    var sadConsoleComponent = new SadConsole.EngineGameComponent(this, () =>
    {
        // Initialization code here
    });
    
    Components.Add(sadConsoleComponent);
    ```
    
    This adds the SadConsole component to the MonoGame `Game` class which in turn will manage calling the `SadConsole.Engine.Update` and `SadConsole.Engine.Render` methods. Those two methods handle watching the keyboard, mouse, logic updates for your console, and drawing the consoles to the screen.
    
5. With the component created and added to MonoGame, we can add the initialization logic for SadConsole. Add the following code lines in place of the `// Initialization code here` code line.

    ```csharp
    SadConsole.Engine.Initialize(GraphicsDevice);
    ```

    Load a font that will be used to render all of the consoles by default. Multiple fonts can be loaded into SadConsole and then referenced by different consoles.
    
    ```csharp
    using (var stream = System.IO.File.OpenRead("Fonts/IBM.font"))
        SadConsole.Engine.DefaultFont = SadConsole.Serializer.Deserialize<SadConsole.Font>(stream);
    
    SadConsole.Engine.Fonts.Add(SadConsole.Engine.DefaultFont.Name, SadConsole.Engine.DefaultFont, true);
    ```
    
    Now that we have things prepared and we're ready to start using a console, we should resize the game window based on our font. This makes sure that every cell of a console would perfectly align to the window and not leave any blank spaces. 
    
    ```csharp
    int width = 80;
    int height = 24;
    
    SadConsole.Engine.DefaultFont.ResizeGraphicsDeviceManager(graphics, width, height, 0, 0);
    ```

    One last thing is that we need to clear the screen every frame. Add this override to the class.

    ```csharp
    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        base.Draw(gameTime);
    }
    ```

6. Back in the *Program.cs* file, you need to have MonoGame run our game class.

    ```csharp
    [STAThread]
    static void Main()
    {
        using (var game = new MyGame())
            game.Run();
    }
    ```
    
7. Run the game.

When the game runs you'll see a blank black window show up. The SadConsole window clears the screen black by default (since a terminal is generally black). In the code we added above we also resized the game window. Our IBM font uses characters that are 8px x 16px in size. We told the game window to be 80 x 24 of those cells.

## Add a console to SadConsole as a test

Normally you create a new class derived from `SadConsole.Consoles.Console` and insert your own logic like keyboard handling, but as an example, we'll create and add a console and print something on it. This way you can see the SadConsole actually work.

Add the following code in the SadConsole initialization, after we call the `ResizeGraphicsDeviceManager` method.

```csharp
SadConsole.Consoles.Console testConsole = new SadConsole.Consoles.Console(80, 24);

testConsole.CellData.Print(2, 2, "Hello world");

SadConsole.Engine.ConsoleRenderStack.Add(testConsole);
```

Now run the project and you'll get a simple window with **Hello world** written on it.

![hello world](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/part-1/hello-world-window.png)

## Closing thoughts

We've initialized MonoGame, configured SadConsole, and displayed a simple console with some character data. Pretty simple huh? A few lines of code and we're off and running.

In the [next step](Roguelike Tutorial Part 2) of the tutorial we'll create our own custom console and display a player character on it.

[Download the source code for this tutorial](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/SadConsole-RoguelikeTutorial%20-%20Part%201.zip?raw=true)