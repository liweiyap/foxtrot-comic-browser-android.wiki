# Coroutines

## Definition of coroutines

A coroutine is an instance of suspendable computation. It is conceptually similar to a thread, in the sense that it takes a block of code to run that works concurrently with the rest of the code. However, a coroutine is not bound to any particular thread. It may suspend its execution in one thread and resume in another one. [(Source)](https://kotlinlang.org/docs/coroutines-basics.html#your-first-coroutine)

## Suspending functions

A suspending function is simply a function with the `suspend` keyword. This keyword allows the function to be paused and resumed at a later time. It can execute a long-running operation and wait for it to complete without blocking the underlying thread, so other coroutines may run and use the underlying thread (i.e. it can execute said long-running operation asynchronously). [(Source)](https://stackoverflow.com/a/52925057/12367873)

Suspending functions can be invoked only by another suspending function or within a coroutine.

