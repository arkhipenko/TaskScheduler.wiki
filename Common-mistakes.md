# Common mistakes

Each item has the sign that you see, the cause, and the correction. The items come from the source of the library. Those marked "tested" were also run as small test sketches.

- [A task never runs](#a-task-never-runs)
- [Tasks run at the wrong time](#tasks-run-at-the-wrong-time)
- [All tasks stop or are late](#all-tasks-stop-or-are-late)
- [The sketch does not build](#the-sketch-does-not-build)
- [The sketch builds but fails when it runs](#the-sketch-builds-but-fails-when-it-runs)
- [Interrupts and threads](#interrupts-and-threads)
- [Sleep](#sleep)

## A task never runs

### `loop()` does not call `execute()`

- **Sign:** no task runs.
- **Cause:** the scheduler does its work only inside `execute()`.
- **Correction:** call `ts.execute()` in `loop()`, and keep the other code in `loop()` short. Each pause in `loop()` is a pause for all tasks.

### The task is not enabled, or not in a scheduler

- **Sign:** one task never runs.
- **Cause:** the last two parameters of the usual constructor are the scheduler and the enable flag. With no scheduler the task is not in a chain, and `enable()` returns `false` (tested). With no enable flag the task is in the chain and stays disabled.
- **Correction:** `Task t(1000, TASK_FOREVER, &callback, &ts, true);` or call `ts.addTask(t)` and `t.enable()`.

### The task is defined before the scheduler

- **Sign:** tasks that were added in their constructors never run (tested).
- **Cause:** global objects of one file are made in the order they are written. A task that is written before its `Scheduler` object adds itself to a scheduler that is not made yet. The scheduler then starts with an empty chain.
- **Correction:** write `Scheduler ts;` before the tasks.

### `init()` is called after the tasks were added

- **Sign:** tasks that were added in their constructors never run. `addTask()` after the `init()` does not help (tested).
- **Cause:** `init()` makes the chain empty. The tasks still point to the scheduler, so `addTask()` does nothing for them.
- **Correction:** do not call `init()` in a sketch that adds tasks in their constructors. The constructor of the scheduler already calls it.

### The task object is local

- **Sign:** a task that is made inside `setup()` never runs (tested).
- **Cause:** a local object ends when the function returns. The task removes itself from the chain at that moment.
- **Correction:** make tasks global objects, or make them with `new` and keep the pointer.

### The runs are used up

- **Sign:** a task with a number of runs works one time. A later `enable()` does not start it again (tested).
- **Cause:** `enable()` does not give the runs back. A task with no runs left is disabled again on the next pass.
- **Correction:** use `restart()` or `restartDelayed()`. They set the number of runs back.

## Tasks run at the wrong time

### The first run comes at once

- **Sign:** a task with an interval of 10 seconds runs at the moment it is enabled (tested).
- **Cause:** this is the design. `enable()` makes the task due now. The interval is the time between two runs.
- **Correction:** use `enableDelayed()` or `restartDelayed()` when the first run must come later.

### Tasks run several times at the start

- **Sign:** after a long `setup()` some tasks run several times with no wait.
- **Cause:** a task that is enabled in its constructor starts its schedule at that moment, before `setup()`. When `loop()` starts, the task is behind its schedule and does the missed runs at once.
- **Correction:** call `ts.startNow()` at the end of `setup()`. See [`startNow()`](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler#void-startnow-bool-arecursive--true).

### A task runs several times after a long callback

- **Sign:** after one long callback a fast task runs several times with no wait.
- **Cause:** the default rule keeps the original schedule and does the missed runs.
- **Correction:** make the long callback shorter ([Writing cooperative callbacks](https://github.com/arkhipenko/TaskScheduler/wiki/Writing-cooperative-callbacks)). If missed runs must be dropped, compile with `_TASK_SCHEDULING_OPTIONS` and select `TASK_SCHEDULE_NC` or `TASK_INTERVAL` for the task ([Compile options](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options#_task_scheduling_options)).

### A task that waits for a status request runs at once

- **Sign:** a task that was started with `waitFor()` runs on the next pass (tested).
- **Cause:** a new `StatusRequest`, and one that completed before, is complete. A task that waits for a complete request is due.
- **Correction:** call `setWaiting()` on the request before `waitFor()`.

## All tasks stop or are late

### A callback waits

- **Sign:** all tasks are late by the same time, or one press of a button is lost now and then.
- **Cause:** a `delay()`, a loop that waits, or a library call that waits inside. While one callback runs, no other task can run.
- **Correction:** see [Writing cooperative callbacks](https://github.com/arkhipenko/TaskScheduler/wiki/Writing-cooperative-callbacks). To find the callback, see [tutorial 9](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-09-Find-the-slow-task).

### `delay()` in a class made from `Task`

- **Sign:** in the mode `_TASK_OO_CALLBACKS`, a `delay(50)` inside `Callback()` does not wait, and the next run of the task comes at a different time (tested).
- **Cause:** `Task` has a method with the name `delay()`. Inside a class made from `Task`, the name `delay` means that method, not the Arduino function. The method moves the next run of the task.
- **Correction:** this is usually what you want in a callback. If you really mean the Arduino function, write `::delay(50)`, and read the item above.

## The sketch does not build

### Multiple definition errors

- **Sign:** the linker reports that functions of `Task` or `Scheduler` are defined more than one time.
- **Cause:** `TaskScheduler.h` holds the code of the library. It is included in more than one source file.
- **Correction:** include `TaskScheduler.h` in one source file only. In all other files include `TaskSchedulerDeclarations.h`. See the example `Scheduler_example16_Multitab`.

### Redefinition of the queue functions

- **Sign:** with `_TASK_THREAD_SAFE`, the compiler reports a redefinition of `_task_enqueue_request` and `_task_dequeue_request` (tested).
- **Cause:** `TaskScheduler.h` holds default versions of the two functions. Your versions are in the same source file.
- **Correction:** put your two functions into a source file of their own that includes `TaskSchedulerDeclarations.h`. See [tutorial 12](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-12-A-complete-irrigation-controller).

### A method does not exist

- **Sign:** the compiler does not find a method such as `waitFor()`, `setTimeout()` or `getStartDelay()`.
- **Cause:** the compile option of that part of the library is not set, or the `#define` comes after the `#include`.
- **Correction:** put the `#define` before `#include <TaskScheduler.h>`. See [Compile options](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options).

## The sketch builds but fails when it runs

### Different options in different files

- **Sign:** a sketch with more than one source file builds, and then tasks do wrong things or the sketch stops.
- **Cause:** the compile options change the size of the `Task` and `Scheduler` objects. One file was compiled with an option and a different file without it.
- **Correction:** put all options into one header that each file includes first, or set them as build flags. See [Compile options](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options#how-to-set-an-option).

## Interrupts and threads

### A handler does too much

- **Sign:** time values are wrong, serial data are lost, or all tasks are late when an interrupt comes.
- **Cause:** the interrupt handler prints, waits or does long work. During a handler `millis()` does not count and `delay()` does not work (Arduino reference).
- **Correction:** the handler stores a value and sets a flag. A task reads the flag and does the work. See [tutorial 8](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt).

### A different thread calls a Task method

- **Sign:** on a board with an RTOS (ESP32, for example), the sketch fails now and then, at different places.
- **Cause:** Task and Scheduler methods have no locks. Only the thread that runs `execute()` can call them.
- **Correction:** compile with `_TASK_THREAD_SAFE` and send requests from the other threads with `requestAction()`. See [Using `_TASK_THREAD_SAFE`](https://github.com/arkhipenko/TaskScheduler/wiki/Using-_TASK_THREAD_SAFE-Compile-Option).

## Sleep

### The processor never sleeps

- **Sign:** with `_TASK_SLEEP_ON_IDLE_RUN` the current of the board does not go down.
- **Cause 1:** a task with an interval of zero (`TASK_IMMEDIATE`) is enabled all the time. The scheduler sleeps only after a pass in which no callback ran.
- **Cause 2:** the library has no sleep function for the board. On ESP32 the sleep function of the library does nothing.
- **Correction:** give the task an interval, or disable it when it has no work. For a board with no sleep function, give the scheduler your own with `setSleepMethod()`. See [tutorial 10](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-10-Save-power-on-a-battery-device).

### Tasks are late after a deep sleep

- **Sign:** after the device wakes from a deep sleep, the times of the tasks are wrong.
- **Cause:** the scheduler uses `millis()`. A sleep mode that stops the timer stops the time of all tasks.
- **Correction:** enable the tasks again after the device wakes. See the note on sleep on the [Concept](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#taskscheduler) page.
