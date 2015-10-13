This page is to help those who use the NuGet package. Check out the [main page](https://github.com/Thraka/SadConsole/wiki) of the wiki if you want to read up on SadConsole in General.

When you use the NuGet package for SadConsole, you are either using it in a MonoGame project or a standard Windows project.

### From a MonoGame project created in Visual Studio
When you used New Project and created a MonoGame project, MonoGame created all of the scaffolding that initializes MonoGame. It's simple to add support for SadConsole to these projects. Only a few things are required.

1. Fonts for your game which were installed with the NuGet package.
2. Modify the Game1.[Initialize](https://github.com/Thraka/SadConsole/wiki#initialize) method.
3. Modify the Game1.[Update](https://github.com/Thraka/SadConsole/wiki#update) method.
4. Modify the Game1.[Draw](https://github.com/Thraka/SadConsole/wiki#draw) method.

The [root of the wiki](https://github.com/Thraka/SadConsole/wiki) provides the code for these steps.

### From a new .NET project
When you create a [new .NET project](#create-a-new-project), and added the [SadConsole NuGet Package](), you must modify it to initialize MonoGame and SadConsole.

1. Create or update the `program.cs` file:

    ```csharp
    using System;

    namespace YourNamespace
    {
        /// <summary>
        /// The main class.
        /// </summary>
        public static class Program
	    {
		    /// <summary>
		    /// The main entry point for the application.
		    /// </summary>
		    [STAThread]
		    static void Main()
		    {
			    using (var game = new Game1())
				    game.Run();
		    }
	    }
    }

    ```

2. Create or update a `game1.cs` file.  
This file contains the initialization code required for MonoGame. In it, the SadConsole engine is initialized.

    ```csharp
    using Microsoft.Xna.Framework;
    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Text;
    using System.Threading.Tasks;

    namespace SadRogueSharp
    {
        public class Game1 : Game
        {
            GraphicsDeviceManager graphics;

            public Game1()
                : base()
            {
                graphics = new GraphicsDeviceManager(this);
                Content.RootDirectory = "Content";

                var sadConsoleComponent = new SadConsole.EngineGameComponent(this, () =>
                {

                    using (var stream = System.IO.File.OpenRead("Cheepicus12.font"))
                        SadConsole.Engine.DefaultFont = SadConsole.Serializer.Deserialize<SadConsole.Font>(stream);


                    SadConsole.Engine.DefaultFont.ResizeGraphicsDeviceManager(graphics, 80, 60, 0, 0);
                    SadConsole.Engine.UseMouse = true;
                    SadConsole.Engine.UseKeyboard = true;

                    var mapConsole = new Consoles.MapConsole(80, 60);

                    SadConsole.Engine.ConsoleRenderStack.Add(mapConsole);

                    SadConsole.Engine.ActiveConsole = mapConsole;
                });

                Components.Add(sadConsoleComponent);
            }

            protected override void Initialize()
            {
                // Makes the mouse visible on top of the game. Does not affect the SadConsole mouse behavior.
                IsMouseVisible = true;

                base.Initialize();
            }

            protected override void LoadContent()
            {
                // LoadContent will be called once per game and is the place to load all of your content.
            }

            protected override void UnloadContent()
            {
                // UnloadContent will be called once per game and is the place to unload all content.
            }

            protected override void Update(GameTime gameTime)
            {
                // Allows the game to run logic such as updating the world,
                // checking for collisions, gathering input, and playing audio.
                base.Update(gameTime);
            }

            protected override void Draw(GameTime gameTime)
            {
                // This is called when the game should draw itself.
                GraphicsDevice.Clear(Color.Black);

                base.Draw(gameTime);
            }
        }
    }
    ```

### Create a new project