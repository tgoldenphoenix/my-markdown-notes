# Python Async

## asyncio Basics

asyncio is a library to write **concurrent** code using the **async/await** syntax.

In async I/O, a program’s event loop—more on that later—runs multiple tasks, allowing each to take turns running at the optimal time.

## Coroutines and Coroutine Functions

At the heart of async I/O is the concept of a `coroutine`, which is an `object` that can suspend its execution and resume it later. In the meantime, it can pass the control to an event loop, which can execute another coroutine. Coroutine objects result from calling a `coroutine function`, also known as an **asynchronous function**. You define one with the `async def` construct.

## The `async` and `await` Keywords

The `await` keyword suspends the execution of the surrounding coroutine and passes control back to the event loop.

## Event loop

kkk

## asyncssh

k

## Terminologies

k
