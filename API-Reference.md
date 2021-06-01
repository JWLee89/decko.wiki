Decko is a decorator-driven utility, which is divided into two main parts

1. Decko - A class-based utility for creating, managing and extending decorators. 
2. [`deckorator`](https://github.com/JWLee89/decko/wiki/Deckorator) - A utility function that removes boilerplate codes when creating decorators and provides a robust, predictable API with built-in type-checking.

## Decko

Decko is a class, and its main-benefit is the tracking of created decorators. The decorators stored and updated in a single source of truth, which is guarded by a lock, ensuring thread-safety. The decko class is useful for tracking the state, statistics of decorators and debugging. One may also disable the debugging features to use decko simply for state management and its event-driven features by disabling the debugging features.

If one wants to only use the utilities designed for removing boilerplate code, the functions in `Decko` are also provided as standalone decorators.

## Deckorator

`deckorator` is the building block of `Decko`. It provides a unified, robust API for building decorators designed to wrap both functions and classes. `It also provides type checking out of the box, encouraging developers to write code that is more predictable and easier to debug.