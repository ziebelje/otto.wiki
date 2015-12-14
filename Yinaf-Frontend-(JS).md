The Yinaf frontend is, at it's core, nothing more than a simple layer-component framework. It offers a few other useful classes that make working with the UI and data very rapid and painless.

Here are the basic parts:

## layer
The best way to think of a layer is as a collection of components. The layer can contain it's own UI elements and styles, but those should mostly be restricted to laying out and organizing components.

## component
A component is the meat of the application. Components can be as large or small as desired, but it is best when they are broken up into manageable chunks to avoid overly complex classes. Components should be designed to be reusable.

## cache
The cache is an incredibly practical means of accessing and changing data. The cache can technically take any form, but it was designed to be nothing more than a local clone of the backend database. Only portions of the database that are actually needed should be loaded into the cache. The cache provides `create`, `read`, `get`, `update`, and `del` methods. An application can actually write to the local cache, then `flush` the changes to the database. However, most of the cache usage in Otto is read-only. Writes to the database are generally more complex and functional in nature due to the integration with home automation hardware.

## envoy
To facilitate asynchronous communication between layers and components, the envoy allows applications to `addEventListener` and `dispatchEvent`. For example, if Component A needs to run a function when a button in Component B is pushed, the envoy can be used to dispatch and listen for the event in both cases instead of passing references to the components around constantly. This asynchronous approach removes a lot of unnecessary complexity.

## state
The state, while not really used by Otto, is a way of adding state to an application that does not persist on reload.

## api
Yinaf provides access to the [Yinaf Backend](Yinaf Backend (PHP)) through the use of the `api` function. API calls can simply be made by calling this function and providing the arguments and desired callbacks.