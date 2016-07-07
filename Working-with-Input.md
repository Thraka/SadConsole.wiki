>**NOTE** This page was written for v2 of SadConsole and has not been reviewed for v3. Most likely things are out of date and incorrect.

The *SadConsole.Engine* static class processes input for the entire SadConsole framework. At this point, it only includes the **Keyboard** and **Mouse** inputs, **Controller** support has not been implemented yet. Processing for input happens in the `Engine.Update(GameTime, bool)` method. 

When the mouse and keyboard information is sent to a console, the *SadConsole.Console.ProcessMouse(SadConsole.Input.MouseInfo)* and the *SadConsole.Console.ProcessKeyboard(SadConsole.Input.KeyboardInfo)* methods will be called, respectively. Each console can indicate if it wants to process the mouse and keyboard input. These two properties, `SadConsole.Console.CanUseKeyboard` and `SadConsole.Console.CanUseMouse`, default to `False`. Regardless of the **Console** settings though, if the Engine's mouse or keyboard processing is turned off, the console will never have these methods called.

#### Engine Input
---
Input processing by the engine can be toggled on or off with the `Engine.UseKeyboard` and `Engine.UseMouse` properties. Both input types are off by default.

The `Engine.ActiveConsole` property specifies which console should receive keyboard events. This console is considered the focused console. No other console will ever receive keyboard input, however, other consoles may receive mouse input. When this property changes, the `Console.Focused()` and `Console.FocusLost()` methods are called on the appropriate consoles.

##### Mouse Details
The mouse works similar to the keyboard. The left and right button states are tracked, as well as any information related to the console under the mouse. The `MouseInfo.ProcessMouse(GameTime)` method is called by the `Engine.Update(GameTime, bool)` method and sets all of the following properties according the current state of the mouse.

| Property           | Description
| ------------------ | ----------------------------------------------------------------
| LeftButtonDown     | The left button is currently down.
| LeftClicked        | The left button was down at the last check but is currently up.
| LeftDoubleClicked  | The left button was just double clicked in under a second.
| RightButtonDown    | The right button is currently down.
| RightClicked       | The right button was down at the last check but is currently up.
| RightDoubleClicked | The right button was just double clicked in under a second.

##### Keyboard Details
The `Engine.Keyboard` property is an instance of the `SadConsole.Input.KeyboardInfo` type. This instance tracks the state of the keyboard throughout the application's lifetime, if the engine has the keyboard enabled. The only extra tracking it does is related to the shift key, alt and ctrl are not currently tracked. The shift state is tracked along with each key that is being pressed. 

The `KeyboardInfo.ProcessKeys(GameTime)` method is called by the `Engine.Update(GameTime, bool)` and tracks the following states for each key through the specified property:

| Key | Description
| --- | -----------
| KeysDown | A collection of all keys that are currently down.
| KeysPressed | A collection of all keys that were down on the last check, but are now up, indicating a key press.
| KeysReleased | A collection of all keys are currently up. This may include keys in the KeysPressed collection.

#### Mouse Input
---
Because the mouse can be used to focus consoles or interact with consoles, such as controls on a `SadConsole.Consoles.ControlsConsole` console, the mouse input is always sent to the `Engine.ConsoleRenderStack` collection. 

##### Focusing Consoles
By default, a console can become the active console by clicking it with the mouse. When the mouse clicks on a console, and the `Console.MouseCanFocus` property is set to true, the `Engine.ActiveConsole` property will be set to the console. Additionally, if the console has a parent, the console will be moved to the top of parent list.

##### Processing Logic
As previously stated, if enabled, the engine will process all consoles in the render stack with the mouse input. However, if the active console has the `Console.ExclusiveMouse` property set to `True`, mouse input will only be processed on the active console, not on any other console. This means that if the active console has exclusive mouse, clicking on other consoles will not focus them, nor will moving other windows around work.

When consoles receive mouse input, they first check to see they are visible and can receive mouse inputs. If both of these conditions are met, then `Input.MouseInfo.Fill(Console)` method is called, passing in the current console. This method determines if the mouse is on the console (`MouseInfo.Console`), and what cell (`MouseInfo.Cell`) it is currently over.

**Note**: If the console is transformed during rendering, besides the normal built in position transforms, mouse events will not respect the repositioning.

If the mouse is over the console, processing will continue. The console will call protected methods based on the state of the mouse, which in turn, raise the appropriate mouse events. `True` is then returned from this message, indicating that it has handled the mouse. If the mouse is not over the console, `False` is returned.

#### Keyboard Input
---
The keyboard input is only ever processed on the active console.

**More to come...**