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

3. Click **Browse** and then type in `sadconsole core` into the search box.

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
    using System;
    using Console = SadConsole.Consoles.Console;

    namespace RoguelikeGame
    {
        class Program
        {
            static void Main(string[] args)
            {
                // Setup the engine and creat the main window.
                SadConsole.Engine.Initialize("IBM.font", 80, 25);

                // Hook the start event so we can add consoles to the system.
                SadConsole.Engine.EngineStart += Engine_EngineStart;

                // Hook the update event that happens each frame so we can trap keys and respond.
                SadConsole.Engine.EngineUpdated += Engine_EngineUpdated;

                // Start the game.
                SadConsole.Engine.Run();
            }

            private static void Engine_EngineStart(object sender, EventArgs e)
            {

            }

            private static void Engine_EngineUpdated(object sender, EventArgs e)
            {

            }
        }

    }
    ```

    >**NOTE**  
    >The namespace for the class should be what you entered in step 6.

12. Save *Program.cs* and go back to the project properties window (step 5).

13. Click the **Startup object** drop down and choose your program class.

    ![project program](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/part-1/project-program.png) 

14. Save the project.

15. Compile and run.

When the game runs you'll see a blank black window show up. The SadConsole window clears the screen black by default (since a terminal is generally black). Our screen was sized to what our font was using. The IBM font we have uses characters that are 8px x 16px in size. We told the game window to be 80 x 24 of those cells.

## Add a console to SadConsole as a test

Normally you create a new class derived from `SadConsole.Consoles.Console` and insert your own logic like keyboard handling, but as an example, we'll create and add a console and print something on it. This way you can see the SadConsole actually work.

Add the following code in the `Engine_EngineStart` method.

```csharp
var defaultConsole = (Console)SadConsole.Engine.ActiveConsole;

defaultConsole.Print(2, 2, "Hello world");
```

Now run the project and you'll get a simple window with **Hello world** written on it.

![hello world](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/part-1/hello-world-window.png)

## Closing thoughts

We've initialized SadConsole and displayed a simple console with some character data. Pretty simple huh? A few lines of code and we're off and running.

In the [next step](Roguelike Tutorial Part 2) of the tutorial we'll create our own custom console and display a player character on it.

[Download the source code for this tutorial](https://github.com/Thraka/SadConsole/blob/gh-pages/images/roguelike-example/SadConsole-RoguelikeTutorial%20-%20Part%201.zip?raw=true)