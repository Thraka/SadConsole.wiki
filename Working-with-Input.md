The *SadConsole.Engine* static class processes input for the entire SadConsole framework. At this point, it only includes the **Keyboard** and **Mouse** inputs, **Controller** support has not been implemented yet. Processing for input happens in the `Engine.Update` method. 

When the mouse and keyboard information is sent to a console, the *SadConsole.Console.ProcessMouse(SadConsole.Input.MouseInfo)* and the *SadConsole.Console.ProcessKeyboard(SadConsole.Input.KeyboardInfo)* methods will be called. Each console can indicate if it wants to process the mouse and keyboard input. These two properties, `SadConsole.Console.CanUseKeyboard` and `SadConsole.Console.CanUseMouse`, default to `True`. Regardless of the **Console** settings though, if the Engine's mouse or keyboard processing is turned off, the console will never have these methods called.

#### Engine input
Input processing by the engine can be toggled on or off with the `Engine.UseKeyboard` and `Engine.UseMouse` properties. Both input types are off by default.

The `Engine.ActiveConsole` property specifies which console should receive keyboard events. This console is considered the focused console. No other console will ever receive keyboard input, however, other consoles may receive mouse input. When this property changes, the `Console.Focused()` and `Console.FocusLost()` methods are called on the appropriate consoles.

When the `Engine.Update` method is called, the input system flows like this: 

1. If `Engine.UseKeyboard` is set, update keyboard state.
2. If `Engine.UseMouse` is set, update mouse state.
3. If `Engine.UseMouse` is set

    If the `ActiveConsole` is set **and** has `ExclusiveFocus` set, call `ActiveConsole.ProcessMouse`.

    \- otherwise -

    Cycle through the `ConsoleRenderStack` and call `ProcessMouse` on each console. Once a cursor is found over a console, the processing will not continue with other consoles.

4. If `Engine.UseKeyboard` is set and `ActiveConsole` is set, call `ActiveConsole.ProcessKeyboard`.
5. Cycle through the `ConsoleRenderStack` and call `Update` on each console.

##### Mouse details
The left and right button states are tracked, as well as any information related to the console under the mouse. The `Engine.Mouse` property is an instance of the `SadConsole.Input.MouseInfo` type and is always available for you to peek at. This state is what is sent to the `Console.ProcessMouse` method.

| MouseInfo Property | Description
| ------------------ | ----------------------------------------------------------------
| LeftButtonDown     | The left button is currently down.
| LeftClicked        | The left button was down at the last check but is currently up.
| LeftDoubleClicked  | The left button was just double clicked in under a second.
| RightButtonDown    | The right button is currently down.
| RightClicked       | The right button was down at the last check but is currently up.
| RightDoubleClicked | The right button was just double clicked in under a second.


##### Keyboard details
The keyboard works similar to the mouse. The `Engine.Keyboard` property is an instance of the `SadConsole.Input.KeyboardInfo` type and is always available for you to peek at. This instance tracks the state of the keyboard throughout the application's lifetime, if the engine has the keyboard enabled. The only extra tracking it does is related to the *shift key*; *alt* and *ctrl* are not currently tracked. The shift state is tracked along with each key that is being pressed. 

The `KeyboardInfo.ProcessKeys(GameTime)` method is called by the `Engine.Update(GameTime, bool)` and tracks the following states for each key through the specified properties:

| KeyboardInfo | Description
| --- | -----------
| KeysDown | A collection of all keys that are currently down.
| KeysPressed | A collection of all keys that were down on the last check, but are now up, indicating a key press.
| KeysReleased | A collection of all keys are currently up. This may include keys in the KeysPressed collection.

#### Mouse input
---
Because the mouse can be used to focus consoles or interact with consoles, such as controls on a `SadConsole.Consoles.ControlsConsole` console, the mouse input is always sent to the `Engine.ConsoleRenderStack` collection. 

##### Focusing consoles with the mouse
By default, a console can become the active console by clicking it with the mouse. When the mouse clicks on a console, and the `Console.MouseCanFocus` property is set to `True`, the `Engine.ActiveConsole` property will be set to the console. 