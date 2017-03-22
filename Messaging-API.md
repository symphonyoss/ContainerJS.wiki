The messaging API is used to send messages between windows.

## Initial Implementation
### Current Support
* **Browser** - `window.postMessage()` can be used to send messages to other windows, as long as there is a reference to the destination window.
* **Electron** - No built in way of doing pure window to window communication. Can be done via `ipc` calls if the other window is known (by id, for example)
* **OpenFin** - Using `fin.desktop.InterApplicationBus`, messages can be send to one or multiple windows. The `send` method takes 4 parameters, `(application uuid, window name (optional), topic, message)`. By providing both the application uuid and the window name, the message bus will send the message to that specific window. The window name can also not be passed, which causes all windows with the application uuid to receive the message. Windows must subscribe to the correct applciation uuids, windows and topics to receive messages, using `subscribe(uuid, name, topic, listener)` where listener is called when a message is received.

## Current Implementation
Initialy, OpenFin's implementation was followed. However, electron has no concept of applications, so instead only 1 id is passed to the send/subscribe functions. In the case of Electron, this is the window Id. For OpenFin, this is the application uuid and the window name concatenated together with a `:`, e.g. `uuid:name`.
* **Browser** - Not currently implemented.
* **Electron** - Uses `ipc` calls, passing the destination window id, topic and message to the main process. The main process then uses the window id to get the browser window object, which can then be sent data via `window.send(...)`. Subscribing is done by passing the window id of the window that is sending the message (similar to OpenFin implementation).
* **OpenFin** - Reuses the native OpenFin implementation, but splits the window id passed in back to the application uuid and window name.