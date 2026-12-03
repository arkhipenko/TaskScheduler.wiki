# Examples index

The library comes with example sketches. In the Arduino IDE they are in the menu File - Examples - TaskScheduler. On GitHub they are in the [`examples`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples) folder.

If you are new to the library, start with the [tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials). Their sketches are in the folder [`examples/Tutorials`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials).

The column "Options" shows the [compile options](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options) that the example turns on. There is no example with the number 22.

## First steps

| Example | What it shows | Options |
|---------|---------------|---------|
| [`Scheduler_example00_Blink`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example00_Blink) | Many ways to blink an LED with tasks. A good first read. | `_TASK_SLEEP_ON_IDLE_RUN`, `_TASK_STATUS_REQUEST` |
| [`Scheduler_example00_Blink_Namespace`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example00_Blink_Namespace) | The blink example with the library in a namespace (`TScheduler.hpp`). | `_TASK_SLEEP_ON_IDLE_RUN`, `_TASK_STATUS_REQUEST` |
| [`Scheduler_example01`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example01) | Three tasks. One task runs 10 times, enables a different task on its first run and disables it on its last run. | none |
| [`Scheduler_example02`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example02) | The same test as example 1. The tasks are added to the scheduler when they are made. | `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example03`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example03) | OnEnable and OnDisable functions. A task that is used as a time limit for a different task. | `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_template`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_template) | An empty sketch with all compile options as comments. A start for a new sketch. | none |

## Events: status requests

| Example | What it shows | Options |
|---------|---------------|---------|
| [`Scheduler_example04_StatusRequest`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example04_StatusRequest) | Three tasks that work together through one `StatusRequest`. | `_TASK_STATUS_REQUEST`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example05_StatusRequest`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example05_StatusRequest) | Three simulated sensors that answer after different times. The smallest value is printed when all three answered. A time limit of 1 second. | `_TASK_STATUS_REQUEST`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example14_Yield`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example14_Yield) | The `yield()` methods of a task and the status request that each task has. WiFi connection and time update on an ESP8266 while LEDs blink. | `_TASK_STATUS_REQUEST`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example17_Timeout`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example17_Timeout) | A time limit for all runs of a task. | `_TASK_TIMEOUT`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example18_StatusRequest_LTS_WDT_Timeout`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example18_StatusRequest_LTS_WDT_Timeout) | Example 5 again, with a timeout, the data pointer of a task and task IDs. | `_TASK_STATUS_REQUEST`, `_TASK_TIMEOUT`, `_TASK_LTS_POINTER`, `_TASK_WDT_IDS`, `_TASK_PRIORITY`, `_TASK_SLEEP_ON_IDLE_RUN`, `_TASK_INLINE`, `_TASK_DEBUG` |
| [`Scheduler_example20_StatusRequest_LTS_WDT_Timeout_Object`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example20_StatusRequest_LTS_WDT_Timeout_Object) | Example 18 again, with several source files and a class for the sensor. | the same as example 18 |
| [`Scheduler_example21_OO_Callbacks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example21_OO_Callbacks) | Example 5 again, with callbacks as virtual methods of a class. | `_TASK_OO_CALLBACKS`, `_TASK_STATUS_REQUEST`, `_TASK_TIMEOUT`, `_TASK_WDT_IDS`, `_TASK_PRIORITY`, `_TASK_SLEEP_ON_IDLE_RUN` |

## Data of a task, and tasks made while the sketch runs

| Example | What it shows | Options |
|---------|---------------|---------|
| [`Scheduler_example08_LTS`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example08_LTS) | Several tasks with one callback. Each task has its own data through the Local Task Storage pointer. | `_TASK_LTS_POINTER`, `_TASK_WDT_IDS`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example15_STDFunction`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example15_STDFunction) | `std::function` callbacks that reach variables of the sketch. | `_TASK_STD_FUNCTION`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example19_Dynamic_Tasks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example19_Dynamic_Tasks) | Tasks that are made with `new` while the sketch runs, and deleted after their last run. | `_TASK_LTS_POINTER`, `_TASK_WDT_IDS`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example19_Dynamic_Tasks_SelfDestruct`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example19_Dynamic_Tasks_SelfDestruct) | The same, but the tasks delete themselves. | `_TASK_SELF_DESTRUCT`, `_TASK_LTS_POINTER`, `_TASK_WDT_IDS`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example19_Dynamic_Tasks_stdQueue`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example19_Dynamic_Tasks_stdQueue) | The same as the first, with a `std::queue` for the tasks to delete. | `_TASK_LTS_POINTER`, `_TASK_WDT_IDS`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example25_SCHEDULER_CHAIN`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example25_SCHEDULER_CHAIN) | Makes 10 tasks and prints the chain of the scheduler. | `_TASK_EXPOSE_CHAIN`, `_TASK_WDT_IDS`, `_TASK_SLEEP_ON_IDLE_RUN` |

## Time, measurement and priority

| Example | What it shows | Options |
|---------|---------------|---------|
| [`Scheduler_example09_TimeCritical`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example09_TimeCritical) | For each run, how late it started and if the task is behind its schedule. | `_TASK_TIMECRITICAL`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example10_Benchmark`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example10_Benchmark) | One million runs of a task with an empty callback. Shows the cost of each compile option. | set by you |
| [`Scheduler_example11_Priority`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example11_Priority) | Two priority layers. | `_TASK_PRIORITY`, `_TASK_TIMECRITICAL`, `_TASK_WDT_IDS`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example12_Priority`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example12_Priority) | Three priority layers. | `_TASK_PRIORITY`, `_TASK_TIMECRITICAL`, `_TASK_WDT_IDS`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example13_Micros`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example13_Micros) | Time in microseconds. | `_TASK_MICRO_RES` |
| [`Scheduler_example24_CPU_LOAD`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example24_CPU_LOAD) | Time in the scheduler, time in sleep and time in callbacks. | `_TASK_TIMECRITICAL`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example26_SCHEDULING_OPTIONS`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example26_SCHEDULING_OPTIONS) | The three rules for the next run after a late run. | `_TASK_SCHEDULING_OPTIONS` |

## Sleep and watchdog

| Example | What it shows | Options |
|---------|---------------|---------|
| [`Scheduler_example06_IDLE`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example06_IDLE) | A test that shows that the processor goes into idle sleep. | set by you |
| [`Scheduler_example07_WDT`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example07_WDT) | A watchdog timer with task IDs and control points finds a task that hangs. AVR boards only. | `_TASK_WDT_IDS`, `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example23_IDLE_Callback`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example23_IDLE_Callback) | Your own sleep function. | `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example28_Tickless`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example28_Tickless) | The time until the next task is due, for sleep under FreeRTOS. | `_TASK_TICKLESS`, `_TASK_SLEEP_ON_IDLE_RUN`, `_TASK_DO_NOT_YIELD` |

## More than one source file, other build systems, threads

| Example | What it shows | Options |
|---------|---------------|---------|
| [`Scheduler_example16_Multitab`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example16_Multitab) | A sketch with several source files: which file includes which header. | `_TASK_SLEEP_ON_IDLE_RUN` |
| [`Scheduler_example27_PlatformIO`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example27_PlatformIO) | The blink example as a PlatformIO project. | build flags in `platformio.ini` |
| [`Scheduler_example29_NonArduino`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example29_NonArduino) | A PlatformIO project for ESP32 that builds the library without `Arduino.h`. | `_TASK_NON_ARDUINO`, `_TASK_HEADER_AND_CPP` and others, as build flags |
| [`Scheduler_example30_THREAD_SAFE`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Scheduler_example30_THREAD_SAFE) | A PlatformIO project for ESP32 with FreeRTOS: requests from an interrupt handler and from a second thread through a queue. | `_TASK_THREAD_SAFE`, `_TASK_HEADER_AND_CPP` and others, as build flags |

## Tutorial sketches

| Folder | What it holds |
|--------|---------------|
| [`Tutorials`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials) | The sketches of the 12 [tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials) and of the quick start. For most jobs there are two sketches: the usual solution, and the same job with tasks. |

## Where to find a topic

| Topic | Tutorial | Examples |
|-------|----------|----------|
| First tasks | [1](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-01-Blink-two-LEDs-at-two-rates), [2](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-02-Blink-an-LED-and-read-a-button) | 0, 1, 2 |
| A number of runs, OnEnable, OnDisable | [3](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-03-Beep-three-times-and-always-end-silent) | 1, 3 |
| A state machine with callbacks | [4](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-04-Run-a-traffic-light-as-a-state-machine) | 0 |
| A job that waits | [5](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-05-Read-a-slow-sensor-without-delay), [6](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-06-Process-many-items-without-a-long-loop) | 14 |
| Status requests and timeouts | [7](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-07-Wait-for-three-sensors-with-a-timeout) | 4, 5, 17, 18, 20, 21 |
| Interrupts | [8](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt) | 30 |
| Measurement | [9](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-09-Find-the-slow-task) | 9, 10, 24 |
| Sleep | [10](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-10-Save-power-on-a-battery-device) | 6, 23, 28 |
| Threads | [11](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-11-Share-data-without-locks-on-ESP32), [12](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-12-A-complete-irrigation-controller) | 30 |
| Priority | - | 11, 12 |
| Several source files | [12](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-12-A-complete-irrigation-controller) | 16, 20, 27, 29, 30 |
