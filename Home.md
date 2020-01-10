# Introduction
YAMSM is a modular state management framework. YAMSM attempts to reduce the boilerplate that plague state management frameworks by adopting an API first design approach. YAMSM is built to be framework agnostic and as light as possible. [Click here](GettingStarted) to get started.
# Features and Principles
YAMSM keeps to the same core principles of most state management frameworks. [Click here](Introduction) for a quick introduction.
- Single source of truth
  
  The state of your application is stored in an object tree within a single store.
- Changes are made with pure functions
  
  To specify how the state tree is transformed by actions, you write transforms which are pure functions.
- State is read-only
  
  The only way to change the state is to dispatch an action, an object describing what happened.

There are however a few core ideas and principles that went into the design of YAMSM that make it different from other state management frameworks.
## Copy On Write
The state management is based on a [copy-on-write](https://en.wikipedia.org/wiki/Copy-on-write) mechanism to manage its internal state. The essential idea is that the state that the store uses is cloned into a temporary volatile state which the transformers can operate on once all the transformations on the state are complete the new transformed state then gets cloned as readonly and acts as the new internal state for the store.
## Modular Composition
The main feature behind YAMSM is its modularity. As applications grow in scale, a store can get really bloated. To help with that, YAMSM allows you to divide your store into isolated modules. Each module can contain its own state, transforms and asyncs. You can then compose multiple modules into a single store. Module definitions are by default registered under the global namespace - which allows multiple modules to react to the same transform/action type - or you can isolate your module completely into its own namespace.
## Side Effects First Class Citizen
With YAMSM application side effects (i.e. asynchronous things like data fetching and impure things like accessing the browser cache) are treated as a first class citizens. As part of composing a store definition YAMSM allows for the provisioning of [async functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function). Async functions make application side effects easier to manage,  more efficient to execute and easy to test, and better at handling failures.
## Tell, Don't Ask
UI frameworks can differ quite widly in how they deal with the change of state, consequently state management can very quickly become overly complicated and fragile. Rather then dealing with the nuances between frameworks YAMSM adopts a [Tell, Don't Ask](https://pragprog.com/articles/tell-dont-ask) principle where the [Store](Store) exposes a [Watch](Store#watch) callback that will fire when the state changes, this gives a robust and predictible approach that any UI framework can adopt.
## Reusability and Extensibility Features
The first design principle behind YAMSM was to focus on how the framework was intended to be used. YAMSM then attempts to provide features that maximise for reuse, extensibility and modularity.
 - ### [Service Injection](Factory)
    YAMSM provides a feature that allows different implementations of services to be injected into modules making it easy to test and debug modules.
 - ### [Config](Config)
    To make modules easily portable in different environments YAMSM provides a feature that allows config values to be supplied to the services before startup.
 - ### [Error Handling](ErrorHandler)
    To ensure the stability and to assit with debugging YAMSM has a default errorhandler that can be overriden in the store builder.
 - ### Middleware
   - ### [Transforms](TransformWrap)
    YAMSM provides an extension point that allows for the intercepting of [Actions](Action) between the [Dispatch](Store#dispatch) of an Action and before the [Transform](Transforms) functions execute. Facilitating a composable chain of responsibility.
   - ### [Asyncs](Middleware)
    YAMSM provides an extension point that allows for the intercepting of [Actions](Action) between the [Dispatch](Store#dispatch) of an Action and before the [Async](Asyncs) functions execute. Facilitating a composable chain of responsibility.
