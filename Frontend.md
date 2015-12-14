The Otto UI is built entirely in JavaScript; there are no templates or HTML pages. Everything is constructed dynamically by creating elements inside of Yinaf components and layers.

The following will assume familiarity with the [Yinaf Frontend (JS)](Yinaf Frontend (JS)). A top-down view is the easiest way to understand the structure.

## Rendering (prelude)
When building a UI, the easiest way to respond to changing data is to simply update the data source, then re-render the portion of the page that has the changes using the updated data source. For example, changing the thermostat mode should create an entirely new mode selector component, then swap out the current mode selector component with the new mode selector component. This will effectively update the highlighted mode without any flicker or unwanted scrolling.

Unfortunately, this approach does not support any form of animation because all changes would be instant. Otto was built to support these types of effects between all manner of interlocking parts without compromising simplicity in design. More on this later.

## Layers
Otto currently has a single layer called the dashboard. The dashboard is responsible for organizing and displaying all of the content. The dashboard is also somewhat of a central controller as it is responsible for dispatching events to its components.

Additionally, the dashboard polls the web server every 5 seconds for updated data. It is important to note that this polling request **should not** make any API calls to third party services. Even if doing that only took a second, doing so is not a reliable or fast way to access the data. The polling request should do nothing more than load data out of a database. The database can then be updated behind the scenes at the appropriate frequency.

## Components
The dashboard is built using a collection of components. The main components on the dashboard are "cards" but anything is fair game. Each of these components are completely custom and are not locked into any special format. Components also have dispatchers. All dynamic data used inside of components should be pulled from the cache.

## Dispatchers
Understanding the dispatchers is critical to understanding how content is rendered. First, every component that sits on the dashboard should have a dispatcher. Second, the dashboard itself also has a dispatcher. A dispatcher is essentially a function that looks at a set of data, compares it to the cache, then dispatches any events based on those changes. It might be used to dispatch an event when a thermostat temperature changes, or the mode, or the setpoint, etc. Any change to any piece of data is fair game.

### Dashboard dispatcher
The dashboard dispatcher doesn't really do much work on it's own. All updates from the polling loop are sent to the dashboard dispatcher. Also, user initiated changes are also sent to the dashboard dispatcher. Everything starts here - if you want to change some data in the cache (either from the polling loop or because the user did something), you need to send that request to the dashboard dispatcher. It will then call all of the individual component dispatchers and trigger the requested events.

### Component dispatchers
Component dispatchers are more customized and are actually responsible for looking at the data and applying logic to it. The thermostat card, for example, will look for a number of changes in the data that is passed to it's dispatcher. For example, the thermostat dispatcher will look at the thermostat's reported temperature property. A certain event (say `thermostat_temperature_change`) will then be dispatched.

## Component listeners
In order to actually change the UI, event listeners must be created that listen for events. Let's take the isolated example of changing the thermostat mode. When the user changes the thermostat mode, a request with the updated mode data will be sent to the dashboard dispatcher. The dashboard dispatcher will then call all of the individual component dispatchers that are present. This would fire the dispatcher on the thermostat mode component. We're back where we started, but that's OK. From there, the thermostat mode dispatcher would notice that the requested mode is different than the current mode, then fire off the `thermostat_mode_change` event. Finally, the `thermostat_mode_change` event listener on the thermostat mode component would fire. This function would then update the currently displayed mode either by adding a class, moving an element, or just re-rendering it if no special effect is wanted.

That all sounds somewhat complicated, slow, and circular, but it's actually quite fast and powerful (although still somewhat complicated). The main benefit to this is that each component can be built in complete isolation and nothing else needs to know about it. It really shines when you want a mode change to change 3 other components as well. In order to do this normally, you would need to pass references to each of the other components to the mode change component and then have the mode change call functions on each of those components manually. This very rapidly spirals out of control once you start wanting multiple things that could possible control the mode. By doing this with the dispatcher, each of those 3 components can simply *listen* for the `thermostat_mode_change` event and then update themselves.


```
                                                                                                            event
                                                                                                              |
                                    +--------------------------+                          +-------------------v------+
                                    | dashboard                |                          | thermostat               |
                                    |                          |                          |                          |
     +------------+   polling (1)   |    +------------+        |   call dispatchers (2)   |    +------------+        |
     | web server <----------------------> dispatcher +-----------------------------+----------> dispatcher +------------> dispatch event (3)
     +-------^----+                 |    +------^-----+        |                    |     |    +------------+        |
             |                      |           |              |                    |     |                          |
+------------v----+                 +--------------------------+                    |     +--------------------------+
| database server |                             |                                   |
+-----------------+                  user-initiated change (1)                      |                       event
                                                                                    |                         |
                                                                                    |     +-------------------v------+
                                                                                    |     | lights                   |
                                                                                    |     |                          |
                                                                                    |     |    +------------+        |
                                                                                    +----------> dispatcher +------------> dispatch event (3)
                                                                                          |    +------------+        |
                                                                                          |                          |
                                                                                          +--------------------------+

```