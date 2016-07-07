>**NOTE** This page was written for v2 of SadConsole and has not been reviewed for v3. Most likely things are out of date and incorrect.

##### Engine
The engine component is the core piece of the engine. It manages the rendering and update logic for all consoles. It also handles all the keyboard and mouse input processing. All consoles that want to be rendered and processed must be added to the engine.

The engine also contains all of the fonts that consoles may use when rendering. A font must be loaded into the engine before any console can be created. The engine can contain multiple fonts along with a default font that consoles will automatically use unless changed.

##### Cell
A cell is the basic element of a cell surface, and it is the single thing that is rendered by the engine. It has a background color, foreground color, a character, and a special effect.

##### Cell Surface
A cell surface is an array of cells that provides an interface for manipulating those cells. Strings can be printed and cells can be recolored or have their character changed. A cell surface is never rendered directly.

##### Cells Renderer
The CellsRenderer class is in charge of drawing and updating a cell surface, implemented as the CellData property. They also have a view port that controls what part of the cell surface to render. This class is the base class for the console.

##### Console
Consoles are classes that reproduce the traditional functionality that a command prompt provides. While the CellsRenderer class only renders a CellSurface, the Console class adds input and cursor handling. It can be configured to act like a traditional command prompt, or just be a dummy screen with which you control everything. It is also the base class for the reset of the Console subtypes.

Multiple consoles can be created and added to the engine, and positioned where you desire through the use of the SadConsole.Engine.ConsoleRenderStack property. Only a single console will ever be designated as the active console which processes keyboard events. The mouse can be processed on only the active console, or on any console that is directly under the mouse.

A Console also provides a cursor that can be controlled by the keyboard or from code. The cursor can be moved in any direction or set to any position, and can type any character or string. The visual aspect of a cursor (blink effect, color, and character) can be customized as well.

##### Font
Fonts are graphics images that are split up to represent individual characters on the screen. The cells of a font are all the same size, but may vary from one font to the other.