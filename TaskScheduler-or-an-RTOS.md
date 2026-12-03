# TaskScheduler or an RTOS?

TaskScheduler is a cooperative scheduler. An RTOS such as FreeRTOS or Zephyr is a preemptive one. They solve the same problem, "do several jobs at the same time", in two different ways. This page helps you to select one for a project. It also shows how to use the two together.

## The difference

- **Cooperative (TaskScheduler):** a task is a function that the scheduler calls. The function runs until it returns. Then the scheduler calls the next one. Nothing stops a function in the middle.
- **Preemptive (RTOS):** a task is a function that usually never returns. It has its own stack. The kernel can stop a task at any instruction and continue a different task, because that task has a higher priority or because a time slice ended.

All the other differences follow from this one.

| | TaskScheduler | Preemptive RTOS |
|---|---|---|
| Who ends a turn | The task: its callback returns | The kernel, at any point |
| Data that tasks share | No lock between callbacks: a callback cannot be cut by a different callback | Needs a mutex, a queue or a different protection |
| Typical defects | One long callback makes all tasks late | Races, deadlocks, a stack that is too small |
| A call that waits (`delay()`, a slow library) | Stops all tasks | Stops only its own task |
| Long work that cannot be cut | Must be cut into short runs | Can run as it is, at a low priority |
| Reaction to an urgent event | After the callback that runs now returns | At once, if the urgent task has the higher priority |
| Stack | One stack for all tasks | One stack for each task. You set its size |
| Processor cores | One scheduler runs in one thread, on one core | Tasks can run on several cores |
| Small boards | Runs on 8-bit boards such as the Arduino Uno | Each task needs RAM for its own stack. On a small board this limits the number of tasks |

Interrupt handlers are the same problem in the two worlds: a handler can run at any point, so data that it shares with tasks needs care. See [tutorial 8](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt).

## What TaskScheduler costs

Measured for the tutorial sketches on an Arduino Uno: the scheduler and two tasks add about 2100 to 2300 bytes of flash and about 120 bytes of RAM to a sketch ([tutorial 1](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-01-Blink-two-LEDs-at-two-rates), [tutorial 2](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-02-Blink-an-LED-and-read-a-button)). Each compile option that you turn on adds to this.

The second cost is a rule for your code: each callback must return quickly. See [Writing cooperative callbacks](https://github.com/arkhipenko/TaskScheduler/wiki/Writing-cooperative-callbacks).

## How to select

These are recommendations, not rules.

**TaskScheduler is a good fit when:**

- The jobs are short: read, compare, switch, send a few bytes.
- The jobs are periodic, or they start on an event.
- Each wait can go to the scheduler: start a sensor now, read it 100 ms later.
- A delay of some milliseconds for a job is acceptable.
- The board is small.
- You want tasks that share data with no locks.

**An RTOS is a good fit when:**

- A job is long and you cannot cut it: heavy computation, or a library that waits inside and that you cannot change.
- A job has a deadline that is shorter than the longest callback of the other jobs.
- The work needs more than one core.
- The code comes from a platform that is already built on RTOS tasks.

**Questions to ask:**

1. What is the longest time one job holds the processor, and can I cut it?
2. What is the shortest deadline in the project?
3. Which data do the jobs share?
4. How much flash and RAM does the board have?

If the answer to question 1 is "short, or I can cut it", a cooperative scheduler is sufficient for most projects, and the shared data of question 3 need no locks.

## The two together

On some boards you do not have to select. On an ESP32 with the Arduino core, FreeRTOS is always there: `loop()` itself runs in an RTOS task.

A design that uses the two:

- **RTOS tasks** for the work that must run in parallel or that waits inside: a network stack, audio, a long computation.
- **TaskScheduler tasks in one thread** for the application logic: states, timeouts, sensors, outputs. They share data with no locks.
- **A queue between the two.** A different thread does not call Task methods. It sends a request with `requestAction()`, and the scheduler does the request in its own thread.

Where to read more:

- [Tutorial 11](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-11-Share-data-without-locks-on-ESP32): the same two jobs as RTOS tasks and as TaskScheduler tasks.
- [Tutorial 12](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-12-A-complete-irrigation-controller): a controller with a request from a second thread.
- [Using `_TASK_THREAD_SAFE`](https://github.com/arkhipenko/TaskScheduler/wiki/Using-_TASK_THREAD_SAFE-Compile-Option): the request queue.
- [`_TASK_TICKLESS`](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options#_task_tickless): let the thread of the scheduler sleep until the next task is due.

## What TaskScheduler is not

- It is not a real-time operating system. It gives no guarantee for the start time of a task: a task starts when it is due and the callback that runs at that moment has returned.
- It cannot stop a callback that does not return. A watchdog timer can find such a callback: see the option [`_TASK_WDT_IDS`](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options#_task_wdt_ids).
- It does not protect data that an interrupt handler or a different thread changes.
