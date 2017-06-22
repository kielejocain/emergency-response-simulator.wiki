# Project Design

To get started, we need to have a conversation about how the simulator will be structured.  Hopefully we can design something that will allow for flexibility and extensibility moving forward, so that we can provide for several solutions to various problems we need to solve.

In particular, we have several issues around fidelities (see [Issue 2](https://github.com/kielejocain/emergency-response-simulator/issues/2)) where solutions could lie on the design side as Chris suggested.  One example is approximating the time for a vehicle to get from one location to another.  There are several approximations of this that involve varying levels of development effort and compute at run-time.  If we encapsulate this computation, it should be easy to substitute one approximation for another; this allows us to develop more complex and (hopefully) accurate methods as time allows, and even to allow for the user to select an approximation through configuration.

## Objects

For the moment, it might be helpful to start listing the objects we will need to have to keep our design flexible.  These objects could be tangible things like a response vehicle or intangible things like a computation that will need to take place.  As we get deeper into the design, we'll want to start to codify the interface of these objects.  If we can take this process far enough, we can code up a skeleton of abstract objects with unimplemented methods that we can then start to pick off one by one.

### State/Driver

As outlined by Alan in [Issue 3](https://github.com/kielejocain/emergency-response-simulator/issues/3), we will need a driver object whose responsibility is to load and maintain a state, handle an event (which should involve delegating work in the appropriate way to modify the state), and export the current state in a way that can be reloaded in the future.

#### Methods

* `loadState(source)`: This loads the driver with a state.  The source could be (a possibly should be allowed to be) multiple things; it could be a file or a query from/relation(s) in a database.

* `handle(Event)`: This event handler takes in an emergency event (probably from a list in the state) and delegates work to the relevant objects that handle state modification (e.g., deciding which resources are deployed and deploying them).

* `exportState(location)`: This exports the current state in some fashion, likely emulating the source of the state on load.  Locations could be a text file or relations in a database.

### Event

An emergency to be handled.  This may just be a data wrapper that allows more intelligent access to event attributes like event type, location, and alarm level.  At the moment I can't think of any necessary methods other than perhaps a constructor method that parses something more raw like a string or table row.

### Resource

Something that is deployed to an Event.  It is possible that this simply ends up meaning a vehicle, but it could also mean human resources as well; that will require further discussion/clarification.  Resources might also need to track whether they are available or deployed.

#### Methods

* `deploy(Event)`: A method that computes whether or not the resource is capable of helping with an event and if so delegates the computation of its travel time to the appropriate computational object.