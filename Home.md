# Introduction
YAMSM is a modular state management framework. YAMSM attempts to reduce the boilerplate that plague state management frameworks by adopting an API first design approach. YAMSM is built to be framework agnostic and as light as possible. It attempts to be - as most statement management solutions do - the "single source of truth" and implements a one way data flow architecture.
# Features
There are a few core ideas and principles that went into the design of YAMSM.
## Copy On Write
The state management is based on a [copy-on-write](https://en.wikipedia.org/wiki/Copy-on-write) mechanism to manage its internal state. The essential idea is that the state that the store uses is cloned into a temporary volatile state which the transformers can operate on once all the transformations on the state are complete the new transformed state then gets cloned as readonly and acts as the new internal state for the store.
## Modular Composition
The main feature behind YAMSM is its modularity. As applications grow in scale, a store can get really bloated. To help with that, YAMSM allows you to divide your store into isolated modules. Each module can contain its own state, transforms and asyncs. You can then compose multiple modules into a single store. Module definitions are by default registered under the global namespace, - which allows multiple modules to react to the same transform/action type - or you can isolate your module completely into its own namespace.
## Async First Class Citizen
With YAMSM the invocation of asynchronous processes like the invocation of services are treated as a first class citizens. As part of composing a store definition YAMSM allows for the provisioning of [async functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function). Async functions make application side effects easier to manage,  more efficient to execute and easy to test.
## Tell, Don't Ask
UI frameworks can differ quite widly in how they deal with the change of state, consequently state management can very quickly become overly complicated and fragile. Rather then dealing with the nuances between frameworks YAMSM adopts a [Tell, Don't Ask](https://pragprog.com/articles/tell-dont-ask). 
> endeavor to tell objects what you want them to do; do not ask them questions about their state, make a decision, and then tell them what to do.