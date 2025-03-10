# Coroutines

## Introduction

### Race conditions

* When 2 threads try to access the same resource and change it at the same time.
* We might not know the order in which the threads attempt to access the resource.
* Solution: Locking

### Deadlocks

* Soldier A has an arrow. Soldier B has a bow.
* Soldier A needs the bow to finish his task, but cannot get the bow because B has locked on to it.
* Soldier B needs the arrow to finish his task, but cannot get the arrow because A has locked on to it.
* TLDR: Thread A holding on to a resource that Thread B needs to finish, whilst Thread B holding on to another resource that Thread A needs to finish.

### Solution to deadlocks

* Order locks

```
arrow.lock();          | arrow.lock();
bow.lock();            | bow.lock();
soldierB.shoot();      | soldierB.shoot();
bow.unlock();          | arrow.unlock();  // no lock ordering
soldierA.shoot();      | soldierA.shoot();  // DEADLOCK: Soldier A needs the bow to finish his task, but cannot get the bow because B has locked on to it.
arrow.unlock();  // OK | bow.unlock();
```

* RAII
  * e.g. `std::lock_guard` wraps around `std::mutex` so it will automatically unlock the mutex on destruction.

* Alternative: COROUTINES
  * TLDR
    * e.g. `CoroutineScope` is a coroutine.
    * not bound to any one thread; may suspend its execution in one thread and resume in another.
    * coroutine executes suspending func.
      * suspending funcs can be paused and resumed at a later time **without blocking** the underlying thread so that other threads may use the coroutine.

## Definition of coroutines

A coroutine, e.g. `CoroutineScope`, is an instance of suspendable computation. It is conceptually similar to a thread, in the sense that it takes a block of code to run that works concurrently with the rest of the code. However, a coroutine is not bound to any particular thread. It may suspend its execution in one thread and resume in another one. [(Source)](https://kotlinlang.org/docs/coroutines-basics.html#your-first-coroutine)

Many coroutines can operate at the same time in a single thread [(Source)](https://www.youtube.com/watch?v=F63mhZk-1-Y&t=435s). Hence, `delay(msec)` is not the same as `Thread.sleep(msec)`.

## Suspending functions

A suspending function is simply a function with the `suspend` keyword. This keyword allows the function to be paused and resumed at a later time. It can execute a long-running operation and wait for it to complete without blocking the underlying thread, so other coroutines may run and use the underlying thread (i.e. it can execute said long-running operation asynchronously). [(Source)](https://stackoverflow.com/a/52925057/12367873)

Suspending functions can be invoked only by another suspending function or within a coroutine. **A suspending function is what a coroutine executes.**

## Motivations vs other approaches

How exactly to prevent our applications from blocking? Whether we're developing desktop, mobile, or even server-side applications, we want to avoid having the user wait or what's worse cause bottlenecks that would prevent an application from scaling. [(Source)](https://kotlinlang.org/docs/async-programming.html)

### Coroutines vs Threads

* Threads are expensive resources.
* Threads are not infinite.
* Some platforms, such as JavaScript, do not even support threads.
* Threads are not easy to debug (e.g. race conditions).

### Coroutines vs Callbacks

* Usually a function that is used as a callback, often ends up needing its own callback. This leads to a series of nested callbacks which lead to incomprehensible code. (See: [Callback Hell/Pyramid of Doom](https://en.wikipedia.org/wiki/Pyramid_of_doom_(programming)).)
* The nesting model makes error handling and propagation of these somewhat more complicated.

### Coroutines vs `AsyncTask`

`AsyncTask` has been deprecated as of API level 30.

`AsyncTask` was intended to enable proper and easy use of the UI thread. However, the most common use case was for integrating into UI, and that would cause `Context` leaks (see: [link](https://proandroiddev.com/a-quick-story-about-async-callbacks-memory-leaks-weakreferences-and-misconceptions-78003b3d6b26) and [link](https://stackoverflow.com/a/58767934/12367873)), missed callbacks, or crashes on configuration changes. It also has inconsistent behaviour on different versions of the platform, swallows exceptions from doInBackground, and does not provide much utility over using `Executor`s directly. [(Source)](https://developer.android.com/reference/kotlin/android/os/AsyncTask)

### Coroutines vs Futures/Promises

* Usually there's a need to learn a completely new API such as `thenCompose()` or `thenAccept()`, which can also vary across platforms.
* Specific return type. The return type moves away from the actual data that we need and instead returns a new type `Promise` which has to be introspected.
* Error handling can be complicated. The propagation and chaining of errors aren't always straightforward.

### Alternative: Reactive extensions (Rx)

The idea behind Rx is to move towards what's called observable streams whereby we now think of data as streams (infinite amounts of data) and these streams can be observed. In practical terms, Rx is simply the **Observer** Pattern with a series of extensions which allow us to operate on the data. "Everything is a stream, and it's observable."

## Dispatchers (`IO`/`Default` vs `Main`) for _main-safety_

_Main-safety_ means that a function is safe to call from the main thread. If a class is doing long-running blocking operations in a coroutine, it's in charge of moving the execution off the main thread using `withContext()`. Suspend functions should be main-safe. [(Source)](https://developer.android.com/kotlin/coroutines/coroutines-best-practices#main-safe)

See [link](https://developer.android.com/kotlin/coroutines/coroutines-adv#main-safety) for when to use each dispatcher, and also an example that explains which line of code is run in which dispatcher.

## Best practices

* [ViewModel classes should prefer creating coroutines instead of exposing suspend functions to perform business logic.](https://developer.android.com/kotlin/coroutines/coroutines-best-practices#viewmodel-coroutines)
* [Inject dispatchers when creating new coroutines or calling `withContext()`.](https://developer.android.com/kotlin/coroutines/coroutines-best-practices#inject-dispatchers) This makes testing easier as you can replace those dispatchers in unit and instrumentation tests with a `TestCoroutineDispatcher` to make your tests more deterministic.

## More Examples

### Documentation

* https://developer.android.com/kotlin/coroutines

### Stack Overflow

* [Calling a suspend function in a non-suspend function](https://stackoverflow.com/questions/60919283/how-to-pass-the-result-of-a-suspending-function-to-a-non-suspending-function)