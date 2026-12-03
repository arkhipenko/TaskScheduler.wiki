# Compile options

TaskScheduler is built for your sketch each time you compile it. Compile options turn parts of the library on. A part that is off costs no flash and no RAM.

All options are off by default.

## How to set an option

Put the `#define` lines before the `#include` line:

```cpp
#define _TASK_STATUS_REQUEST
#define _TASK_TIMEOUT
#include <TaskScheduler.h>
```

With PlatformIO or a different build system you can set them as build flags:

```ini
build_flags =
    -D _TASK_STATUS_REQUEST
    -D _TASK_TIMEOUT
```

**Each source file that includes a TaskScheduler header must see the same options.** The options change the size of the `Task` and `Scheduler` objects. If two files see different options, the sketch can build and then fail when it runs. With more than one source file, put the options in one header that each file includes first, or use build flags. See [Common mistakes](https://github.com/arkhipenko/TaskScheduler/wiki/Common-mistakes).

## All options

| Option | What it turns on |
|--------|------------------|
| [`_TASK_MICRO_RES`](#_task_micro_res) | Time in microseconds |
| [`_TASK_TIMECRITICAL`](#_task_timecritical) | Start delay, overrun and CPU load data |
| [`_TASK_SCHEDULING_OPTIONS`](#_task_scheduling_options) | Rule for the next run after a late run |
| [`_TASK_TIMEOUT`](#_task_timeout) | Time limit for a task and for a status request |
| [`_TASK_PRIORITY`](#_task_priority) | Priority layers of schedulers |
| [`_TASK_STATUS_REQUEST`](#_task_status_request) | Tasks that wait for an event |
| [`_TASK_LTS_POINTER`](#_task_lts_pointer) | A data pointer for each task |
| [`_TASK_WDT_IDS`](#_task_wdt_ids) | Task IDs and control points |
| [`_TASK_SELF_DESTRUCT`](#_task_self_destruct) | A task that is deleted when it is disabled |
| [`_TASK_EXPOSE_CHAIN`](#_task_expose_chain) | Access to the chain of tasks |
| [`_TASK_STD_FUNCTION`](#_task_std_function) | `std::function` callbacks |
| [`_TASK_OO_CALLBACKS`](#_task_oo_callbacks) | Callbacks as virtual methods of a class |
| [`_TASK_SLEEP_ON_IDLE_RUN`](#_task_sleep_on_idle_run) | Sleep after a pass with no work |
| [`_TASK_TICKLESS`](#_task_tickless) | Time until the next task is due |
| [`_TASK_THREAD_SAFE`](#_task_thread_safe) | Requests from other threads through a queue |
| [`_TASK_ISR_SUPPORT`](#_task_isr_support) | Control methods in RAM on ESP chips |
| [`_TASK_DO_NOT_YIELD`](#_task_do_not_yield) | No `yield()` call in `execute()` |
| [`_TASK_INLINE`](#_task_inline) | All methods declared `inline` |
| [`_TASK_HEADER_AND_CPP`](#_task_header_and_cpp) | The library as a separate source file |
| [`_TASK_NON_ARDUINO`](#_task_non_arduino) | Build without `Arduino.h` |
| [`_TASK_DEBUG`](#_task_debug) | All members public |
| [`_TASK_DEFINE_MILLIS`](#_task_define_millis) | Deprecated |

## Time and scheduling

### `_TASK_MICRO_RES`

All time values (interval, delay, timeout) are in microseconds, not milliseconds. The scheduler uses `micros()`.

- The constants `TASK_MILLISECOND`, `TASK_SECOND`, `TASK_MINUTE` and `TASK_HOUR` change with the option. Write intervals with them and the sketch works in both resolutions.
- This option turns `_TASK_SLEEP_ON_IDLE_RUN` off.
- Example: `Scheduler_example13_Micros`.

### `_TASK_TIMECRITICAL`

The scheduler keeps, for each run of a task, when the run started against its plan.

- `Task::getStartDelay()` gives the time from the planned start of this run to its real start. Zero means the run started on time.
- `Task::getOverrun()` gives the time from this start to the next planned start. A negative value means the next run is already due: the task is behind its schedule. The callback is too long, or the interval is too short.
- `Scheduler::isOverrun()` tells if the current task is behind its schedule.
- `Scheduler::cpuLoadReset()` starts a measurement. `getCpuLoadTotal()` then gives the time since the reset, `getCpuLoadCycle()` the time in the scheduler passes without the callbacks, and `getCpuLoadIdle()` the time in the sleep function. All three are in microseconds.
- See [tutorial 9](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-09-Find-the-slow-task) and the examples `Scheduler_example09_TimeCritical` and `Scheduler_example24_CPU_LOAD`.

### `_TASK_SCHEDULING_OPTIONS`

Each task can select the rule for its next run with `setSchedulingOption()`:

- `TASK_SCHEDULE` (default): the schedule has priority, with catch-up. The scheduler keeps the original schedule. Runs that were missed are done at once, so that the number of runs stays correct.
- `TASK_SCHEDULE_NC`: the schedule has priority, without catch-up. The scheduler keeps the original schedule. Runs that were missed are not done.
- `TASK_INTERVAL`: the interval has priority. The next run is planned from the start of this run, not from the original schedule.
- Example: `Scheduler_example26_SCHEDULING_OPTIONS`.

### `_TASK_TIMEOUT`

A task can have a time limit for all of its runs together (`Task::setTimeout()`). When the limit is reached, the scheduler disables the task, wherever it is in its runs. A `StatusRequest` can have a time limit too (`StatusRequest::setTimeout()`).

- See [tutorial 7](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-07-Wait-for-three-sensors-with-a-timeout) and the example `Scheduler_example17_Timeout`.

### `_TASK_PRIORITY`

Layers of priority. You make more than one scheduler and connect them with `setHighPriorityScheduler()`. The scheduler looks at the tasks of a higher layer more frequently. Use it only for tasks that need it: each layer adds work to each pass.

- See [Task priority](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#task-priority-and-cooperative-multitasking-1) and the examples `Scheduler_example11_Priority` and `Scheduler_example12_Priority`.

## Events and data

### `_TASK_STATUS_REQUEST`

`StatusRequest` objects: a task can wait for an event, and tasks can signal events to each other.

- Each task also has a status request of its own. It becomes active when the task is enabled and complete when the task is disabled. A different task can wait for it (`getInternalStatusRequest()`).
- See [StatusRequest API](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request), [tutorial 7](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-07-Wait-for-three-sensors-with-a-timeout) and the examples `Scheduler_example04_StatusRequest` and `Scheduler_example05_StatusRequest`.

### `_TASK_LTS_POINTER`

Local Task Storage: each task has a `void*` pointer that you set to a variable or a structure of that task. One callback can then serve many tasks: it gets the pointer of the task that runs (`Scheduler::currentLts()`) and casts it to the correct type.

- Example: `Scheduler_example08_LTS`.

### `_TASK_WDT_IDS`

Task IDs and control points, to find a task that hangs.

- Each task has an ID. By default the IDs are 1, 2, 3 and so on, in the order the tasks are made. You can set your own ID. IDs are unsigned integers.
- Each task has one control point, an unsigned integer that the callback sets as it goes. The scheduler sets it to zero before each call of the callback.
- A watchdog timer handler can read the ID and the control point of the task that did not return.
- Example: `Scheduler_example07_WDT` (AVR boards only).

### `_TASK_SELF_DESTRUCT`

A task can be deleted when it is disabled (`setSelfDestruct()`). Use it only for tasks that you made with `new`.

- Example: `Scheduler_example19_Dynamic_Tasks_SelfDestruct`.

### `_TASK_EXPOSE_CHAIN`

Access to the chain of tasks: `Scheduler::getFirstTask()` and `getLastTask()`, `Task::getPreviousTask()` and `getNextTask()`.

- Example: `Scheduler_example25_SCHEDULER_CHAIN`.

## Callbacks

### `_TASK_STD_FUNCTION`

Callbacks are `std::function` objects, so you can use lambda captures and bound member functions. From version 4.0.0 the library does not limit this option to ESP boards. The toolchain of your board must have the standard `<functional>` header.

- Example: `Scheduler_example15_STDFunction`.

### `_TASK_OO_CALLBACKS`

Callbacks are virtual methods. You make a class from `Task` and write `Callback()`, `OnEnable()` and `OnDisable()`.

- `Callback()` returns `true` when it did work. A pass counts as idle (and can lead to sleep) only if no `Callback()` returned `true`.
- `setCallback()`, `setOnEnable()` and `setOnDisable()` are not available in this mode.
- Example: `Scheduler_example21_OO_Callbacks`.

## Power

### `_TASK_SLEEP_ON_IDLE_RUN`

After a pass in which no callback ran, the scheduler calls a sleep function.

| Board | What the sleep function of the library does |
|-------|---------------------------------------------|
| AVR | Idle sleep (`SLEEP_MODE_IDLE`) until the next interrupt. The timer of `millis()` gives an interrupt about each millisecond. |
| Teensy, STM32F1 (libmaple core) | Waits for the next interrupt (`wfi` instruction) |
| ESP8266 | Calls `delay(1)` when the pass took less than `_TASK_ESP8266_DLY_THRESHOLD` microseconds (default 200) |
| MSP432 | Calls `delay(1)` |
| MSP430 | Calls `sleep(1)` |
| ESP32 and all other boards | Nothing |

- Give the scheduler your own sleep function with [`setSleepMethod()`](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler#void-setsleepmethodsleepcallback-acallback).
- A task with an interval of zero (`TASK_IMMEDIATE`) that is enabled all the time prevents the sleep: no pass is idle.
- Not available with `_TASK_MICRO_RES`.
- The scheduler uses `millis()`. If you put the device into a deeper sleep that stops the timer, the time of all tasks stops too. See the note on the [Concept](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#taskscheduler) page.
- See [tutorial 10](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-10-Save-power-on-a-battery-device) and the examples `Scheduler_example06_IDLE` and `Scheduler_example23_IDLE_Callback`.

### `_TASK_TICKLESS`

For FreeRTOS and similar systems. After `execute()`, `getNextRun()` gives the time until the next pass is necessary, or 0 if `execute()` must be called again at once. The thread of the scheduler can sleep for that time.

- Example: `Scheduler_example28_Tickless`.

## Threads and interrupts

### `_TASK_THREAD_SAFE`

For systems with more than one thread (FreeRTOS, Zephyr, more than one core). Only the thread that runs `execute()` calls Task and Scheduler methods directly. Other threads send requests with `Scheduler::requestAction()`. The requests go into a queue, and the scheduler does them in its own thread.

- You write the two queue functions. They must be in a source file of their own, not in the file that includes `TaskScheduler.h`.
- See [Using `_TASK_THREAD_SAFE`](https://github.com/arkhipenko/TaskScheduler/wiki/Using-_TASK_THREAD_SAFE-Compile-Option), [tutorial 12](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-12-A-complete-irrigation-controller) and the example `Scheduler_example30_THREAD_SAFE`.

### `_TASK_ISR_SUPPORT`

On ESP8266 and ESP32 this option puts some Task control methods into RAM (IRAM), so that an interrupt handler can call them. Use it together with `_TASK_THREAD_SAFE` to send requests from an interrupt handler.

- On ESP32 it can be used together with `_TASK_NON_ARDUINO` from version 4.1.2. Earlier versions also needed `_TASK_SLEEP_ON_IDLE_RUN` to compile.
- On AVR boards this option has no effect and is not needed: an interrupt handler can call Task methods directly. Keep such calls rare and prefer a flag that a task reads ([tutorial 8](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt)).

### `_TASK_DO_NOT_YIELD`

`execute()` does not call `yield()` after each task. From version 4.0.0 this option is available on all boards. Use it when an RTOS gives `yield()` and your own code must decide when to call it.

## Build

### `_TASK_INLINE`

All Task and Scheduler methods are declared `inline`. Use it when the header is included in more than one source file.

### `_TASK_HEADER_AND_CPP`

The code of the library is compiled as a separate source file (`TaskScheduler.cpp`) and is not part of each file that includes the header. Use it outside the Arduino IDE (PlatformIO, CMake, a Makefile). From version 4.0.0.

### `_TASK_NON_ARDUINO`

The library builds without `Arduino.h`. You write these functions:

- `unsigned long _task_millis()` - not necessary with `_TASK_MICRO_RES`
- `unsigned long _task_micros()` - with `_TASK_MICRO_RES`, `_TASK_TIMECRITICAL` or `_TASK_SLEEP_ON_IDLE_RUN`
- `void _task_yield()` - not necessary with `_TASK_DO_NOT_YIELD`

In a header-only build, define them in the source file that includes `TaskScheduler.h`. In a split build (`_TASK_HEADER_AND_CPP`), define them, not `static`, in one source file (from version 4.1.1; see the example `Scheduler_example29_NonArduino`). This option is available from version 4.0.0. It replaces `_TASK_DEFINE_MILLIS` and `_TASK_EXTERNAL_TIME`.

### `_TASK_DEBUG`

All methods and variables are public. For debugging only. Do not use it in the final sketch.

### `_TASK_DEFINE_MILLIS`

Deprecated in version 4.0.0. Use `_TASK_NON_ARDUINO`.
