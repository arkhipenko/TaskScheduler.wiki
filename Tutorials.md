# TaskScheduler tutorials

Each tutorial takes one common job. Most of them show the usual solution, show where that solution fails, and then solve the job with TaskScheduler.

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

The tutorials go from simple jobs to complex ones. Each one uses what the tutorials before it showed.

**First tasks**

| # | Job | What it shows | Board |
|---|-----|---------------|-------|
| 1 | [Blink two LEDs at two rates](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-01-Blink-two-LEDs-at-two-rates) | Two tasks, each with its own interval | Arduino Uno |
| 2 | [Blink an LED and read a button](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-02-Blink-an-LED-and-read-a-button) | One task for each job | Arduino Uno |
| 3 | [Beep three times and always end silent](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-03-Beep-three-times-and-always-end-silent) | A number of runs, OnEnable, OnDisable | Arduino Uno |
| 4 | [Run a traffic light as a state machine](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-04-Run-a-traffic-light-as-a-state-machine) | One callback for each state | Arduino Uno |

**Work that takes time**

| # | Job | What it shows | Board |
|---|-----|---------------|-------|
| 5 | [Read a slow sensor without `delay()`](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-05-Read-a-slow-sensor-without-delay) | Request, wait, read | Arduino Uno |
| 6 | [Process many items without a long loop](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-06-Process-many-items-without-a-long-loop) | The scheduler counts the loop | Arduino Uno |
| 7 | [Wait for three sensors with a timeout](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-07-Wait-for-three-sensors-with-a-timeout) | A status request with a timeout | Arduino Uno |

**Interrupts, measurement and power**

| # | Job | What it shows | Board |
|---|-----|---------------|-------|
| 8 | [React to an interrupt](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt) | The handler stores, a task works | Arduino Uno |
| 9 | [Find the slow task](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-09-Find-the-slow-task) | Start delay, runs behind schedule, run time | Arduino Uno |
| 10 | [Save power on a battery device](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-10-Save-power-on-a-battery-device) | Sleep when no task is due | Arduino Uno |

**More than one thread**

| # | Job | What it shows | Board |
|---|-----|---------------|-------|
| 11 | [Share data without locks on ESP32](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-11-Share-data-without-locks-on-ESP32) | The same jobs in one thread | ESP32 |
| 12 | [A complete irrigation controller](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-12-A-complete-irrigation-controller) | All methods in one sketch, and a request from a second thread | Arduino Uno, ESP32 |

## How each tutorial is built

1. **The job** - what the sketch must do.
2. **The usual solution** - the code most people write first.
3. **How it fails** - a test that you can repeat.
4. **The TaskScheduler solution** - the same job with tasks.
5. **What to measure** - numbers that show the difference.
6. **The limits** - what the TaskScheduler solution does not do.

Two tutorials are different. Tutorial 9 shows a tool to measure tasks, and tutorial 12 puts all methods into one sketch. They have no usual solution to compare with.

## How the numbers were made

- **Sketch size:** each Uno sketch was built with PlatformIO (AVR GCC 7.3.0, Arduino AVR core 5.2.0).
- **Simulation:** the Uno sketches were run on a PC with a simulated clock and simulated pins. The simulation shows what the logic of the sketch does. It does not show the exact timing of a real board.
- **Not measured on a board:** no sketch of the tutorials was run on a board for these pages. The tutorials say which numbers come from the simulation and which results are only expected. Run the sketches on your board and compare.

## Before you start

- Install the library: in the Arduino IDE open the Library Manager and search for `TaskScheduler`.
- Read the short introduction on the [Concept](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling) page if you want the terms first. You can also start with tutorial 1 directly.

## After the tutorials

- [Writing cooperative callbacks](https://github.com/arkhipenko/TaskScheduler/wiki/Writing-cooperative-callbacks) - the rules for callbacks on one page.
- [Common mistakes](https://github.com/arkhipenko/TaskScheduler/wiki/Common-mistakes) - when a sketch does not do what you expect.
- [TaskScheduler or an RTOS?](https://github.com/arkhipenko/TaskScheduler/wiki/TaskScheduler-or-an-RTOS) - how to select the tool for a project.
- [Examples index](https://github.com/arkhipenko/TaskScheduler/wiki/Examples-index) - all example sketches of the library.
