This page is to help those who use the NuGet package for SFML. Check out the [main page](https://github.com/Thraka/SadConsole/wiki) of the wiki if you want to read up on SadConsole in General.

>**IMPORTANT**  
>SadConsole for SFML uses NuGet package [Graphnode.SFML.Net](https://www.nuget.org/packages/Graphnode.SFML.Net).  
>This project includes the SFML binaries for your convenience. If you get an error about **image format**, set your project to target *x86* as your output binary, not ~~AnyCPU~~ or ~~x64~~. This is in your project **Properties** > **Build** > **General section** > **Platform target**. 

If you've already got an app loaded and just need the code for *program.cs* skip down to step 4.

### From a new .NET project

>**NOTE**
>SadConsole for SFML targets .NET 4.0. You may use a higher version if necessary.

If you're creating a new project from scratch, the best way would be to:

1. Create a new **Windows/Classic Desktop/Empty Project** project type.
2. Right-click on the project and click Manage NuGet Packages.
3. Search for [SadConsole.Core.SFML](https://www.nuget.org/packages/SadConsole.Core.SFML/) and add it.

    >TIP:  
    >If you're using **Linux**, NuGet may not setup your project correctly. Look at the folder containing your project. Add any **.font** and **.png** to your project and set them to **Copy to output folder**.
    
4. Add a new code file to your project named `Program.cs`. If it already exists, modify it.

    Paste in the following code. Remember your namespace and adjust the `MyNamespace` code below to match your default namespace.

    ```csharp
    using System;
    using Console = SadConsole.Consoles.Console;
    using SadConsole.Consoles;
    using SFML.Graphics;

    namespace MyNamespace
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
                var defaultConsole = (Console)SadConsole.Engine.ActiveConsole;

                defaultConsole.Print(1, 1, "Welcome to SadConsole", ColorHelper.Aqua, ColorHelper.Black);
            }

            private static void Engine_EngineUpdated(object sender, EventArgs e)
            {

            }
        }
    }
    ```

5. In the project properties, set the **Output type** to **Windows Application**.
6. In the project properties, make sure the **Startup object** is set to your `Program` class.
7. Press F5 to run.

## Next steps

Now that you have the project created and working, check out the [existing tutorials](Tutorials). These will walk you through the basics.