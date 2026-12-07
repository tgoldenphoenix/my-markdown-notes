# Python Async

## asyncio Basics

asyncio is a library to write **concurrent** code using the **async/await** syntax.

In async I/O, a program’s event loop—more on that later—runs multiple tasks, allowing each to take turns running at the optimal time.

Async I/O is a single-threaded, single-process technique that uses `cooperative multitasking`. Async I/O gives a feeling of concurrency despite using a single thread in a single process.

## Async I/O in Context

Using `async def` for functions that perform blocking operations—such as standard file I/O or synchronous network requests—will block the entire event loop, negate the benefits of async I/O, and potentially reduce your program’s efficiency. Only use `async def` functions for `non-blocking operations`.

## Coroutines and Coroutine Functions

At the heart of async I/O is the concept of a `coroutine`, which is an `object` that can suspend its execution and resume it later. In the meantime, it can pass the control to an `event loop`, which can execute another coroutine. Coroutine objects result from calling a `coroutine function`, also known as an **asynchronous function**. You define one with the `async def` construct.

## The `async` and `await` Keywords

The `await` keyword suspends the execution of the surrounding coroutine and passes control back to the event loop. When Python encounters an `await f()` expression in the scope of a `g()` coroutine, `await` tells the event loop: suspend the execution of `g()` until the result of `f()` is returned. In the meantime, let something else run.

The benefit of awaiting something, including `asyncio.sleep()`, is that the surrounding function can temporarily cede control to another function that’s more readily able to do something immediately. In contrast, `time.sleep()` or any other blocking call is incompatible with asynchronous Python code because it stops everything in its tracks for the duration of the sleep time.

Finally, when you use `await f()`, it’s required that `f()` be an object that’s **awaitable**, which is either another coroutine or an object defining an `.__await__()` [special method](https://realpython.com/python-magic-methods/) that returns an [iterator](https://realpython.com/ref/glossary/iterator/). For most purposes, you should only need to worry about coroutines.

## Event loop

In asynchronous programming, an event loop is like an [infinite loop](https://realpython.com/python-while-loop/#intentional-infinite-loops) that monitors coroutines, takes feedback on what’s idle, and looks around for things that can be executed in the meantime. It’s able to wake up an idle coroutine when whatever that coroutine is waiting for becomes available.

The recommended way to start an event loop in modern Python is to use `asyncio.run()`. This function is responsible for getting the event loop, running tasks until they complete, and closing the loop. You can’t call this function when another async event loop is running in the same code.

## asyncssh

k

## Others

**`__aenter__`** is _a special Python method (dunder method) that defines the asynchronous setup step for an **asynchronous context manager**_. It is automatically awaited when execution enters an `async with` block.

## Terminologies

k
