Given the complexities of modern javascript applications, our code must manage more state than ever before. Managing this ever-changing state is hard.  At some point, you no longer understand what happens in your app as you have lost control over the when, why, and how of its state. When a system is opaque and non-deterministic, it's hard to reproduce bugs or add new features. [^1]


State Management frameworks like YAMSM attempt to create a predictable state container for JavaScript apps. They help you write applications that behave consistently, run in different environments, and are easy to test. YAMSM attempts to make state mutations predictable by imposing certain restrictions on how and when updates can happen.

State Management can be described in three fundamental principles: [^2]

## Single source of truth
The state of your whole application is stored in an object tree within a single store.

This makes it easy to create universal apps, as the state from your server can be serialized and hydrated into the client with no extra coding effort. A single state tree also makes it easier to debug or inspect an application; it also enables you to persist your app's state in development, for a faster development cycle. Some functionality which has been traditionally difficult to implement - Undo/Redo, for example - can suddenly become trivial to implement, if all of your state is stored in a single tree.

## State is read-only
The only way to change the state is to emit an action, an object describing what happened.

This ensures that neither the views nor the network callbacks will ever write directly to the state. Instead, they express an intent to transform the state. Because all changes are centralized and happen one by one in a strict order, there are no subtle race conditions to watch out for. As actions are just plain objects, they can be logged, serialized, stored, and later replayed for debugging or testing purposes.

## Changes are made with pure functions
To specify how the state tree is transformed by actions, you write pure transforms.

Transforms are just pure functions that take the previous state and an action. You can start with a single transform, and as your app grows, split it off into smaller transforms that manage specific parts of the state tree. Because transforms are just functions, you can control the order in which they are called, pass additional data, or even make reusable transforms for common tasks such as pagination

By defining and separating the concepts involved in state management and enforcing rules that maintain independence between views and states, we give our code more structure and maintainability.

# YAMSM Life Cycle

![Lifecycle](StateFlow.png)

A Component will dispatch an Action which will first go through the middleware components before going through all the transform functions. The transform functions update the store. If there are any async functions that need to be called for an action those are fired as well in a fire and forget manner. When the store is finally updated the watch event is triggered and all callbacks listening to watch event are then fired. It's in the watch callback that the component gets the opportunity to update it's state.

[^1]: YAMSM is based of Redux, this was taken from [Redux](https://redux.js.org/introduction/motivation)

[^2]: Generalized from [Redux](https://redux.js.org/introduction/three-principles)