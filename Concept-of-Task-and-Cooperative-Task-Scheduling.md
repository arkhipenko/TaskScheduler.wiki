# Task
#### [Task](#task)
   * [Tasks](#tasks)
   * [Schedulers](#schedulers)
   * [TaskScheduler](#taskscheduler)
#### [Compile parameters.](#compile-parameters-1)
#### [Task priority and cooperative multitasking.](#task-priority-and-cooperative-multitasking-1)  

See also: [Tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials) | [Compile options](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options) | [Writing cooperative callbacks](https://github.com/arkhipenko/TaskScheduler/wiki/Writing-cooperative-callbacks) | [Common mistakes](https://github.com/arkhipenko/TaskScheduler/wiki/Common-mistakes)  

---

## Tasks:
“Task” is an action, a part of the program logic, which requires scheduled execution. A concept of Task combines the following aspects:
   1. Program code performing specific activities (callback methods)  
   2. Execution interval  
   3. Number of execution iterations  
   4. (Optionally) Execution start event (Status Request)  
   5. (Optionally) Pointer to a Local Task Storage area
   6. Overall task timeout

### Tasks
   **Tasks** perform certain functions, which could require periodic or one-time execution, update of specific variables, or waiting for specific events. Tasks also could be controlling specific hardware, or triggered by hardware interrupts.  

For execution purposes Tasks are linked into execution chains, which are processed by the Scheduler in the order they were added (linked together).  

**TaskScheduler supports layered task prioritization. Please refer to [this chapter](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#task-priority-and-cooperative-multitasking-1) of this manual for details.**  

Each task performs its function via a callback method. Scheduler calls Task’s callback method periodically until task is disabled or runs out of iterations. In addition to “regular” callback method, two additional methods could be utilized for each task: a callback method invoked every time the task is enabled, and a callback method invoked once when the task is disabled. Those two special methods allow tasks to properly initiate themselves for execution, and clean-up after execution is over (E.g., setup pin modes on enable, and always bring pin level to LOW at the end).  

Tasks are responsible for supporting **cooperative multitasking** by being “good neighbors”, i.e., running their callback methods quickly in a non-blocking way, and releasing control back to scheduler as soon as possible.  

### Schedulers
**Scheduler** is executing Tasks' callback methods in the order the tasks were added to the chain, from first to last. Scheduler stops and exists after processing the chain once in order to allow other statements in the main code of `loop()` method to run.  This is referred to as a **“scheduling pass”**.  
(Normally, there is no need to have any other statements in the `loop()` method other than the Scheduler's [`execute()`](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler#bool-execute) method).  

**Below is the flowchart of a Task lifecycle:**
![](https://github.com/arkhipenko/TaskScheduler/raw/master/extras/TaskScheduler_html.png)  

### TaskScheduler

**TaskScheduler** library maybe compiled with different compilation controls enabled/disabled. This is a way to limit TaskScheduler functionality (and size) for specific purpose (sketch). This is achieved by defining specific `#define` parameters before `TaskScheduler.h` header file.  
   Specifically:  

If compiled with `_TASK_SLEEP_ON_IDLE_RUN` enabled, the scheduler will place processor into **IDLE** sleep mode (for approximately `1` ms, as the timer interrupt will wake it up), after what is determined to be an “idle” pass. An Idle Pass is a pass through the task chain when no Tasks were scheduled to run their callback methods. This is done to avoid repetitive idle passes through the chain when no tasks need to be executed. If any of the tasks in the chain always requires immediate execution (`aInterval = 0`), then there will be no `IDLE` sleep between task's callback method execution.  

**NOTE:** Task Scheduler uses `millis()` (or `micros()`) to determine if tasks are ready to be invoked. Therefore, if you put your device to any “deep” sleep mode disabling timer interrupts, the `millis()`/`micros()` count will be suspended, leading to effective suspension of scheduling. Upon wake up, active tasks need to be re-enabled, which will effectively reset their internal time scheduling variables to the new value of `millis()`/`micros()`. Time spent in deep sleep mode should be considered  

“frozen”, i.e., if a task was scheduled to run in `1 second` from `now`, and device was put to sleep for `5 minutes`, upon wake up, the task will still be scheduled `1 second` from the time of wake up. Executing `enable()` method on this tasks will make it run as soon as possible. This is a concern only for tasks which are required to run in a truly periodical manner (in absolute time terms).  

In addition to time-only (`millis()`/`micros()` only)  invocation, tasks can be scheduled to wait on an event employing `StatusRequest` objects (more about Status Requests later). Consider a scenario when one task (`t1`) is performing a function which affects execution of many tasks (`t2`, `t3`). In this case the task `t1` will “signal” completion of its function via Status Request object. Tasks `t2` and `t3` are “waiting” on the same Status Request object. As soon as status request completes, `t2` and `t3` are activated.  

Alternative scenario is the ne task (`t1`) and waiting for the completion of a number of tasks (`t2`, `t3`). When done, `t2` and `t3` signal completion of their functions, t1 is invoked.  

   Please see the code examples at part [Implementation scenarios and ideas](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas), and included with the library package for details.

### Compile parameters
The library can be compiled in several configurations. Each part of the library that not every sketch needs is behind a compile option: a `#define` that you put before the `#include` of the library header.  

```cpp
#define _TASK_STATUS_REQUEST
#define _TASK_TIMEOUT
#include <TaskScheduler.h>
```

All options are off by default.  

**The full list of options, with a description of each one, is now on its own page: [Compile options](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options).**  


### Task priority and cooperative multitasking

`TaskScheduler` supports task prioritization. Priority is associated with a **Scheduler**, not individual **Tasks**, hence the concept of priority layers. Tasks subsequently are assigned to schedulers corresponding to their desired priority. The lowest priority Scheduler is called **“base scheduler”** or **“base layer”**. Let’s call higher priority schedulers by their priority number, with larger number corresponding to higher priority of task execution.  

Task prioritization is achieved by executing the entire chain of tasks of the higher priority scheduler for every single step (task) of the lower priority chain. **Note** that actual callback method invocation depends on priority and the timing of task schedule. However, higher priority tasks are evaluated more frequently and are given priority in case of scheduling collision.  

For most tasks `TaskScheduler` does not need task priority functionality. Prioritization requires additional scheduling overhead, and should be used only for critical tasks.  

A few points on that:  

1. Plain (non-layered) execution chain is simple and efficient. The main idea is to minimize scheduling overhead by Scheduler going through the chain. Each priority layer adds scheduling overhead to overall task chain execution. Let’s review 3 scenarios:  

**i. Flat chain of 7 tasks:**  
      Scheduling evaluation sequence: 
```
                           1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7
```  
Scheduling overhead:  
`O = B * T = 7 * 18 = 126 microseconds`,  
Where:
   * `O` – scheduling overhead
   * `B` – number of tasks in the base layer
   * `T` – scheduling overhead of a single task execution evaluation (currently with Arduino Uno running at `16 Mhz` is between `15` and `18` microseconds).

  **ii. Two priority layers of 7 tasks.**  
      Tasks 1, 2, 3, 4, 5 are base priority and 6, 7 are higher priority:  
      Scheduling evaluation sequence:  
```
            6 -> 7 -> 1 -> 6 -> 7 -> 2 -> 6 -> 7 -> 3 -> 6 -> 7 -> 4 -> 6 -> 7 -> 5
```
Scheduling overhead:  
`O = (B + B * P1) * T = (5 + 5 * 2) * 18 = 270 microseconds`,  
Where:
   * `O`  – scheduling overhead
   * `B`  – number of tasks in the base layer
   * `P1` – number of tasks in the priority 1 layer
   * `T`  – scheduling overhead of a single task execution evaluation (currently with Arduino Uno running at `16 Mhz` is between `15` and `18` microseconds).

   **iii. Three priority layers of 7 tasks.**  
      Tasks 1, 2, 3, are base priority, 4, 5 are priority 1, and 6, 7 are priority 2:  
      Scheduling evaluation sequence:  
```      
      6 -> 7 -> 4 -> 6 -> 7 -> 5 -> 1 -> 6 -> 7 -> 4 -> 6 -> 7 -> 5 -> 2 ->6 -> 7 -> 4 -> 6 -> 7 -> 5 -> 3
```
Scheduling overhead:
`O = (B + B * P1 + B * P1 * P2) * T = (3 + 3 * 2 + 3 * 2 * 2) * 18 = 378 microseconds`,  
Where:
   * `O`  – scheduling overhead
   * `B`  – number of tasks in the base layer
   * `P1` – number of tasks in the priority 1 layer
   * `P2` – number of tasks in the priority 2 layer
   * `T`  – scheduling overhead of a single task execution evaluation (currently with Arduino Uno running at `16 Mhz` is between `15` and `18` microseconds).  

Scheduling overhead of a 3 layer prioritization approach is 3 times higher than that of a flat execution chain. Do evaluate if task prioritization is really required for your sketch.  

2. `TaskScheduler` is **NOT** a pre-emptive multi-tasking library. Nor is it a Real-Time OS. There is no way to break execution of one task in favor of another. Therefore callback methods require careful programming for cooperative behavior.  
This has, however, significant benefits: you don't need to worry about concurrency inside the callback method, since only one callback method runs at a time, and could not be interrupted. All resources are yours for that period of time, no one can switch the value of variables (except interrupt functions of course...), etc. It is a stable and predictable environment, and it helps a lot with writing stable code.  

You do not always need priority layers for an urgent task. A shorter interval, or two tasks with the same callback at different places of the chain, can be sufficient. See [Give an urgent task more turns](https://github.com/arkhipenko/TaskScheduler/wiki/Writing-cooperative-callbacks#give-an-urgent-task-more-turns).  

3. Use short efficient callback methods written for cooperative multitasking.  

The rules for callbacks, with code for each rule, are now on their own page: [Writing cooperative callbacks](https://github.com/arkhipenko/TaskScheduler/wiki/Writing-cooperative-callbacks). In short:  

   * Do not use `delay()` in a callback. Cut the callback in two and let the scheduler wait.  
   * Do not wait in a loop, and give `pulseIn()` a short timeout.  
   * Do not run long loops. Let the scheduler count the loop.  
   * Cut a long callback into steps with `setCallback()`.  
   * Compile with `_TASK_TIMECRITICAL` and measure if your tasks are behind schedule.  

The [tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials) show each rule in a complete sketch.
