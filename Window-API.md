The window API is used to create new windows, including child windows.

## Initial Implementation
The initial attempt to create windows was by using `window.open()`. However, this implementation was inconsistent between Electron, OpenFin and the browser:
* **Electron** - Created a new window and returned a `BrowserWindowProxy` object which gave limited control over the new window. The new window was completely independent of the original window.
* **OpenFin** - Created a new window that was a child of the parent window (i.e. closed when the parent did).
* **Browser** - Opened a new tab or window, depending on the user's preferences.

## Current Implementation
* **Electron** - Sends a synchronous `ipc` call, which returns the new window object as an independent window. Can be passed `child=yes` as a feature to create the new window as a child of the main window.
* **OpenFin** - Creates a new application via `fin.desktop.Application` by default, which runs completely independently from the main window. If `child=yes` is specified in features, a new window is created via `fin.desktop.Window` which creates a new window as a child of the current window.
* **Browser** - Still uses window.open (as there is no concept of a child window in the browser). Ignores any child feature passed to it.

All of the window implementations support blur, focus and close, as well as Electron and OpenFin supporting show and hide. The browser does not have any way of showing or hiding a window, even one that was created by the current window. _Note: The Electron implementation of these methods is currently synchronous, whereas OpenFin uses asynchronous calls. This will be changed in the future to make the API consistent._

The window object also has static methods `getCurrentWindowId()` and `getCurrentWindow()`.

## Window Options
Currently the shared options between Electron and OpenFin are implemented using the Electron names. Browser however, overrides most options sent to it using the users options so it only appears that width and height work.

A table of supported options and methods can be found [here](https://github.com/ScottLogic/ssf-desktop-wrapper/blob/master/packages/api-specification/src/window/window-api-compatability.md). It also shows what methods they use from Electron and OpenFin.