# TaskScheduler tutorials

Each tutorial takes one common job. It shows the usual solution, shows where that solution fails, and then solves the job with TaskScheduler.

All sketches are in the [`examples/Tutorials`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials) folder of the library. The automated builds of the project compile each of them.

## What cooperative multitasking is

- Your program is a set of tasks. Each task has a callback function.
- The scheduler calls one callback at a time. A callback runs to its end. The scheduler never stops one callback to run another.
- What you get: data that tasks share cannot change in the middle of a callback. You need no locks and no separate stack for each task.
- What you pay: one slow callback delays all the other tasks.

Three rules follow from this. All tutorials use them.

1. A callback does a small piece of work and returns.
2. A callback does not wait. No `delay()`, no loop that waits for an event.
3. If a job must wait, the callback tells the scheduler when to call it again.

## The tutorials

| # | Job | What it shows | Board |
|---|-----|---------------|-------|
| 2 | [Blink an LED and read a button](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-02-Blink-an-LED-and-read-a-button) | One task for each job | Arduino Uno |
| 5 | [Read a slow sensor without `delay()`](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-05-Read-a-slow-sensor-without-delay) | Request, wait, read | Arduino Uno |
| 8 | [React to an interrupt](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt) | The handler stores, a task works | Arduino Uno |
| 11 | [Share data without locks on ESP32](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-11-Share-data-without-locks-on-ESP32) | The same jobs in one thread | ESP32 |

This is the first set. The numbers follow the order of the full series, from simple jobs to complex ones. More tutorials will fill the gaps.

## How each tutorial is built

1. **The job** - what the sketch must do.
2. **The usual solution** - the code most people write first.
3. **How it fails** - a test that you can repeat.
4. **The TaskScheduler solution** - the same job with tasks.
5. **What to measure** - numbers that show the difference.
6. **The limits** - what the TaskScheduler solution does not do.

## How the numbers were made

- **Sketch size:** each Uno sketch was built with PlatformIO (AVR GCC 7.3.0, Arduino AVR core 5.2.0).
- **Simulation:** the Uno sketches were run on a PC with a simulated clock and simulated pins. The simulation shows what the logic of the sketch does. It does not show the exact timing of a real board.
- The tutorials say which numbers come from the simulation. Run the sketches on your board and compare.

## Before you start

- Install the library: in the Arduino IDE open the Library Manager and search for `TaskScheduler`.
- Read the short introduction on the [Concept](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling) page if you want the terms first. You can also start with tutorial 2 directly.
