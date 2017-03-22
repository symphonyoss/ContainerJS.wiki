# App API

The App API provides information and control for the application's lifecycle.

## Initial implementation

The initial implementation of the App API exposes `app` as an object, with a `ready` method which can be used to determine when the API is ready to be used.

* **Browser** - this is effectively an no-op
* **Electron**
  * main process - uses [`app.on('ready', callback)`](https://electron.atom.io/docs/api/app/#event-ready) to ensure that Electron has finished initializing
  * renderer process - this is effectively an no-op
* **OpenFin** - uses [`fin.desktop.main(callback)`](http://cdn.openfin.co/jsdocs/stable/) to ensure the OpenFin API is ready to use

In the Electron main process, a callback style API is used; in the Electron renderer process, the browser and OpenFin, a promise style API is used.