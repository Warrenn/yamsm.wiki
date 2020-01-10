# Introduction
YAMSM is a modular state management framework. YAMSM attempts to reduce the boilerplate that plague state management frameworks by adopting an API first design approach. YAMSM is built to be framework agnostic and as light as possible. 
# Features and Principles
YAMSM keeps to the same core principles of most state management frameworks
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
The main feature behind YAMSM is its modularity. As applications grow in scale, a store can get really bloated. To help with that, YAMSM allows you to divide your store into isolated modules. Each module can contain its own state, transforms and asyncs. You can then compose multiple modules into a single store. Module definitions are by default registered under the global namespace, - which allows multiple modules to react to the same transform/action type - or you can isolate your module completely into its own namespace.
## Async First Class Citizen
With YAMSM the invocation of asynchronous processes like the invocation of services are treated as a first class citizens. As part of composing a store definition YAMSM allows for the provisioning of [async functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function). Async functions make application side effects easier to manage,  more efficient to execute and easy to test.
## Tell, Don't Ask
UI frameworks can differ quite widly in how they deal with the change of state, consequently state management can very quickly become overly complicated and fragile. Rather then dealing with the nuances between frameworks YAMSM adopts a [Tell, Don't Ask](https://pragprog.com/articles/tell-dont-ask) principle where the [Store](https://github.com/Warrenn/yamsm/wiki/Store) exposes a [Watch](https://github.com/Warrenn/yamsm/wiki/Store#watch) callback that will fire when the state changes, this gives a robust and predictible approach that any UI framework can adopt.
## Data Flow
First the UI will dispatch an action. First the wraps run in a chain of responsibility then through all the matching transforms. Once the state has been transformed the new state is passed to the async wraps. Once all the wraps have executed the async functions are executed in parallel. If the async function calls a service the function can then dispatch another action.
