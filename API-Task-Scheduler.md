# [API DOCUMENTATION](https://github.com/arkhipenko/TaskScheduler/wiki/API-Documentation)
## TASK SCHEDULER:
#### [CREATION:](#creation)
* [Scheduler()](#scheduler)
* [~Scheduler()](#scheduler-1)
* [void init()](#void-init)
* [void addTask(Task& aTask)](#void-addtasktask-atask)
* [void deleteTask(Task& aTask)](#void-deletetasktask-atask)
* [void allowSleep(bool aState)](#void-allowsleepbool-astate)
* [void setSleepMethod(SleepCallback aCallback)](#void-setsleepmethodsleepcallback-acallback)
* [void enableAll(bool aRecursive = true)](#void-enableallbool-arecursive--true)
* [void disableAll(bool aRecursive = true)](#void-disableallbool-arecursive--true)
* [Task* getCurrentTask()](#task-getcurrenttask)
* [Task* getFirstTask()](#task-getfirsttask)
* [Task* getLastTask()](#task-getlasttask)
* [void* currentLts()](#void-currentlts)
* [void startNow (bool aRecursive = true)](#void-startnow-bool-arecursive--true)
* [long timeUntilNextIteration (Task& aTask)](#long-timeuntilnextiteration-task-atask)
* [bool execute()](#bool-execute)
* [bool isOverrun()](#bool-isoverrun)
#### [SCHEDULER STATISTICS:](#scheduler-statistics-1)
* [unsigned long getActiveTasks()](#unsigned-long-getactivetasks)
* [unsigned long getTotalTasks()](#unsigned-long-gettotaltasks)
* [unsigned long getInvokedTasks()](#unsigned-long-getinvokedtasks)
* [unsigned long getChainLength()](#unsigned-long-getchainlength)
#### [TICKLESS OPERATION:](#tickless-operation-1)
* [unsigned long getNextRun()](#unsigned-long-getnextrun)
#### [THREAD SAFE OPERATION:](#thread-safe-operation-1)
* [bool requestAction(...)](#bool-requestaction)
#### [CONTROL:](#control-1)
* [void enable()](#void-enable)
* [void disable()](#void-disable)
* [void resume()](#void-resume)
* [void pause()](#void-pause)
* [bool isEnabled()](#bool-isenabled)
* [_task_scheduler_state_t getState()](#_task_scheduler_state_t-getstate)
#### [TASK PRIORITY:](#task-priority-1)
* [void setHighPriorityScheduler(Scheduler* aScheduler)](#void-sethighpriorityschedulerscheduler-ascheduler)
* [static Scheduler& currentScheduler()](#static-scheduler-currentscheduler)
#### [CPU LOAD MONITORING:](#cpu-load-monitoring-1)
* [void cpuLoadReset()](#void-cpuloadreset)
* [unsigned long getCpuLoadCycle()](#unsigned-long-getcpuloadcycle)
* [unsigned long getCpuLoadIdle()](#unsigned-long-getcpuloadidle)
* [unsigned long getCpuLoadTotal()](#unsigned-long-getcpuloadtotal)
#### [CONSTANTS](#constants-1)

---
#### CREATION:
* ##### Scheduler()
```cpp
Scheduler();
```
Default constructor. 
Takes no parameters. Creates task scheduler with default parameters and an empty task queue. 
**NOTE:** a Scheduler must be constructed before any Task that is constructed with a pointer to it (declare the scheduler first). Starting with v4.1.0 Scheduler objects are not copyable - pass them by reference or pointer.

* ##### ~Scheduler()
```cpp
~Scheduler();
```
Introduced in v4.1.0. Detaches every task still in the chain, exactly as `deleteTask()` would, so tasks that outlive the scheduler never reference it. Tasks keep their enabled state and their `OnDisable` methods are not called. A detached task can be added to another scheduler. (Earlier versions had no destructor: destroying a scheduler before its tasks made the task destructors use freed memory.)

* ##### void init()
```cpp
void init();
```
Initializes the task queue and scheduler parameters. Executed as part of the constructor, so it does not need to be explicitly called after creation.  
**Note:** if compiled with `_TASK_SLEEP_ON_IDLE_RUN` enabled, the scheduler is allowed to put the processor into IDLE sleep mode by default. `init()` sets this back to the default. If you turned sleep off with the `allowSleep()` method, call `allowSleep(false)` again after `init()`. 

* ##### void addTask(Task& aTask)
```cpp
void addTask(Task& aTask);
```
Adds task `aTask` to the execution queue (or chain) of tasks by appending it to the end of the chain. If two tasks are scheduled for execution, the sequence will match the order in which tasks were appended to the chain. However, in reality, due to different timing of task execution, the actual order may be different.  
**Note:** Currently, changing the execution sequence in a chain dynamically is not supported.  
If you need to reorder the chain sequence - initialize the scheduler and re-add the tasks in a different order.  

* ##### void deleteTask(Task& aTask)
```cpp
void deleteTask(Task& aTask);
```
Deletes task `aTask` from the execution chain. The chain of remaining tasks is linked together (i.e., if original task chain is `1 -> 2 -> 3 -> 4`, deleting `3` will result in `1 -> 2 -> 4`).  
**Note:** it is not required to delete a task from the chain. A disabled task will not be executed anyway, but you save a few microseconds per scheduling pass by deleting it, since it is not even considered for execution.  
An example of proper use of this method would be running some sort of `initialize` task in the chain, and then deleting it from the chain since it only needs to run once. 

* ##### void allowSleep(bool aState)
```cpp
void allowSleep(bool aState);
```
Available in the API only if compiled with `_TASK_SLEEP_ON_IDLE_RUN` enabled. 

Controls whether scheduler is allowed (`aState = true`), or not (`aState = false`) to put processor into IDLE sleep mode in case no tasks are scheduled to run.  
The `default` behavior of scheduler upon creation is to allow sleep mode. 

**NOTE:** only one scheduler puts the processor to sleep: the most recently constructed one, or the one that called `setSleepMethod()` last. With layered priority (`_TASK_PRIORITY`), `setHighPriorityScheduler()` turns sleep off on the higher priority scheduler, and starting with v4.1.0 the base scheduler takes the sleep role over from its higher priority schedulers. Before v4.1.0, declaring `Scheduler r, hpr;` (base first, as in examples 11 and 12) meant that no scheduler ever slept. 

* ##### void setSleepMethod(SleepCallback aCallback)
```cpp
void setSleepMethod(SleepCallback aCallback);
```
Available in the API only if compiled with `_TASK_SLEEP_ON_IDLE_RUN` enabled.

Allows control over how the microcontroller invokes IDLE SLEEP function. 
As a reminder: IDLE SLEEP is considered by Task Scheduler if after checking all
the tasks in the execution chain none were found ready to invoke their callback methods. 
Such run is considered to be an "idle" run. Since Task Scheduler default scheduling resolution
is 1 millisecond, such situation means none of the tasks are scheduled as 'immediate', and it
is safe to assume nothing will change for the next 1 millisecond. 

Under such conditions, Task Scheduler calls a custom supplied method which implements
IDLE sleep function specific to a particular microcontroller and/or a use case. 

Functional prototype for the callback method is as follows:
```cpp
SleepCallback customCallback (unsigned long aDeltaTime);
```
The `aDeltaTime` variable is set to the number of **microseconds** TaskScheduler was active in the
execution pass. This time interval could be evaluated by the callback method to perform a
more precise scheduling.

Please refer to example 23 for details.

* ##### void enableAll(bool aRecursive = true)
* ##### void disableAll(bool aRecursive = true)
```cpp
void enableAll(bool aRecursive = true);
void disableAll(bool aRecursive = true);
```
`enable`s and `disable`s (respectively) all tasks in the chain. Convenient if you need to `enable/disable` majority of the tasks (i.e. `disable` all and then `enable` one).   
If support for layered task priority is `enabled`, supplying `aRecursive` parameter will `enable/disable` higher priority tasks as well (`true, default`), or tasks only on this priority layer (`false`). 

* ##### Task* getCurrentTask()
```cpp
Task* getCurrentTask();
```
Returns a pointer to the task, currently executing via `execute()` loop **OR** for `OnEnable` and `OnDisable` methods, reference to the task being `enabled` or `disabled`.   
This distinction is important because one task can activate the other, and `OnEnable` should be referring to the task being enabled, not being executed.   
Could be used by callback methods to identify which Task actually invoked this callback method.

**Please NOTE:** The use of the previous form `Task& currentTask()` is **deprecated** (but still supported for backward compatibility). Starting with v4.0.7 the deprecated `currentTask()` returns a safe sentinel when called outside of a task callback (previously it would dereference a NULL `iCurrent` pointer and crash). As of v4.0.8 the sentinel is also available under `_TASK_OO_CALLBACKS` (where `Task` is abstract because `Callback()` is pure virtual) -- a local concrete subclass stubs it out. New code should use `getCurrentTask()` and check for a `NULL` return.

* ##### Task* getFirstTask()
```cpp
Task* getFirstTask();
```
If compiled with `_TASK_EXPOSE_CHAIN` option, returns pointer to the first task in the execution chain of the current scheduler.

* ##### Task* getLastTask()
```cpp
Task* getLastTask();
```
If compiled with `_TASK_EXPOSE_CHAIN` option, returns pointer to the last task in the execution chain of the current scheduler.

* ##### void* currentLts()
```cpp
void* currentLts();
```
Returns pointer to Local Task Storage of the task, currently executing via `execute()` loop **OR** for `OnEnable` and `OnDisable` methods, task being `enabled` or `disabled`.   

* ##### void startNow (bool aRecursive = true)
```cpp
void startNow (bool aRecursive = true);
```
Sets **ALL active tasks** in the execution chain to start execution immediately. Should be placed at the end of `setup()` method to prevent task execution race due to long running setup tasks (hardware initialization, etc.) following task activation.   
If support for layered task priority is `enabled`, supplying `aRecursive` parameter will set immediate execution for higher priority tasks as well (`true, default`), or tasks only on this priority layer (`false`).   
**NOTE:** if `setup()` method does not contain long running tasks, use of `startNow()` method is not necessary. Alternatively, all tasks could be enabled after long-running `setup()` processes, thus eliminating the need to use `startNow()` method.   
**NOTE:** Any tasks which should execute after a `delay`, should be explicitly delayed after call to `startNow()` method. 

* ##### long timeUntilNextIteration (Task& aTask)
```cpp
long timeUntilNextIteration (Task& aTask);
```
Inquire when a particular Task is scheduled to run next time.  
Returns time in `millis` (or `micros`) until the next scheduled iteration of a task.  
Returns `0` if next iteration is already due (or overdue).  
Returns `-1` if a Task is not active or waiting on an event, and next iteration runtime cannot be determined. 

* ##### bool execute()
```cpp
bool execute();
```
Executes one scheduling pass, including (in case of the base priority scheduler) end-of-pass sleep. This method should be placed inside the `loop()` method of the sketch. Since **execute** exits after every pass, you can put additional statements after **execute** inside the `loop()`.

**If layered task prioritization is enabled, all higher priority tasks will be evaluated and invoked by the base `execute()` method. There is no need to call `execute()` of the higher priority schedulers explicitly.**  

Generally, base priority execute will perform the following steps:  
1. Call higher priority scheduler's execute method, if provided.
2. Ignore task completely if it is disabled.
3. Disable task if it ran out of iterations (calling `OnDisable`, if necessary).
4. Check if task is waiting on a `StatusRequest` object, and make appropriate scheduling arrangements
5. Perform necessary timing calculations
6. Invoke task's callback method, if it is time to do so, and one is provided. 
7. Put microcontroller to sleep (if requested and supported) if none of the tasks were invoked.   

Returns `true` if the pass was idle: no callback was invoked. With `_TASK_OO_CALLBACKS`, a pass is idle when no `Callback()` returned `true` (v4.1.0; earlier versions used the return value of the last invoked task only).

**Please NOTE:** schedule-related calculations are performed prior to task's callback method invocation. This allows tasks to manipulate their runtime parameters (like execution interval) directly.

* ##### bool isOverrun()
```cpp
bool isOverrun();
```
If library is compiled with `_TASK_TIMECRITICAL` enabled, this method returns true if currently invoked task has overrun its scheduled start time when it was invoked. Returns false if task has been invoked according to schedule.

---
#### SCHEDULER STATISTICS:
Starting with v4.0.0 the scheduler maintains per-pass counters that let a sketch observe how busy the scheduler has been. These counters are always available (no compile-time guard). The active/total/invoked counters are updated during each `execute()` pass; `getChainLength()` is updated in O(1) inside `addTask()`/`deleteTask()` so it is accurate even before the first `execute()` call (v4.0.7).

* ##### unsigned long getActiveTasks()
```cpp
unsigned long getActiveTasks();
```
Returns the number of *enabled* tasks counted during the most recent scheduling pass. A fresh scheduler (before `execute()` has been called) returns 0.

* ##### unsigned long getTotalTasks()
```cpp
unsigned long getTotalTasks();
```
Returns the number of tasks walked during the most recent scheduling pass (enabled or not). Before the first `execute()` call this returns 0 - use `getChainLength()` if you need an accurate count at construction time.

* ##### unsigned long getInvokedTasks()
```cpp
unsigned long getInvokedTasks();
```
Returns the number of task callbacks that were actually invoked during the most recent scheduling pass. A value of 0 means the pass was idle and (if `_TASK_SLEEP_ON_IDLE_RUN` is enabled) the scheduler invoked its sleep callback.  
With `_TASK_OO_CALLBACKS` every `Callback()` invocation is counted, including those that return `false`, so an idle pass can have a non-zero count. Before v4.1.0 this counter was always 0 in OO mode.

* ##### unsigned long getChainLength()
```cpp
unsigned long getChainLength();
```
Introduced in v4.0.7. Returns the current number of tasks in this scheduler's chain. Unlike `getTotalTasks()`, this counter is updated inside `addTask()` and `deleteTask()` in O(1) time, so it is correct immediately after chain construction and does not require an `execute()` pass to become valid.

---
#### TICKLESS OPERATION:
* ##### unsigned long getNextRun()
```cpp
unsigned long getNextRun();
```
Available when compiled with `_TASK_TICKLESS`. After a scheduling pass, returns how long the scheduler can wait before its next pass, in milliseconds (or microseconds with `_TASK_MICRO_RES`):
* `0` - call `execute()` again without waiting. This is returned after a pass that invoked a callback, when a task is already due, when any task is waiting on a StatusRequest (the event can occur at any time), and when no task is enabled.
* a non-zero value - the time until the earliest task needs a scheduling pass.

The RTOS wrapper running `execute()` in its own thread can use this value to block on a queue / event group with a precise timeout rather than polling. The wrapper must also wake up when another thread or an ISR requests work; the scheduler does not do that by itself.

See example 28 (`Scheduler_example28_Tickless`) for a FreeRTOS integration template.

**Note:** with `_TASK_TIMEOUT`, a task's timeout counts when it expires before the task's next run (fix in v4.0.3; corrected in v4.1.0, where a task without a timeout made the value 0). Starting with v4.1.0 the value is also correct across a `millis()`/`micros()` rollover, as long as task intervals stay below about 24.8 days (2^31 time units).

---
#### THREAD SAFE OPERATION:
* ##### bool requestAction(...)
```cpp
bool requestAction(_task_request_t* aRequest);
bool requestAction(void* aObject, _task_request_type_t aType,
                   unsigned long aParam1, unsigned long aParam2,
                   unsigned long aParam3, unsigned long aParam4,
                   unsigned long aParam5);
```
Available when compiled with `_TASK_THREAD_SAFE`. Queues a Task or StatusRequest method invocation for the scheduler thread to process during its next `execute()` pass, instead of calling the method directly. Returns `true` if the request was successfully enqueued.

The full list of supported request types (`TASK_REQUEST_*` and `TASK_SR_REQUEST_*`), the queue contract you must implement (`_task_enqueue_request` / `_task_dequeue_request`) and a FreeRTOS example are documented in [Using `_TASK_THREAD_SAFE` Compile Option](https://github.com/arkhipenko/TaskScheduler/wiki/Using-_TASK_THREAD_SAFE-Compile-Option). See also example 30 (`Scheduler_example30_THREAD_SAFE`).

---
#### CONTROL:
* ##### void enable()
```cpp
void enable();
```
Starts scheduling (following the previous disable directive). 

  **NOTE:** `enable`/`disable` completely stops scheduling of the tasks on this priority level and immediately returns from `execute` method without evaluating idle sleep conditions. 

* ##### void disable()
```cpp
void disable();
```
Stops scheduling (following the previous enable directive). 

  **NOTE:** `enable`/`disable` completely stops scheduling of the tasks on this priority level and immediately returns from `execute` method without evaluating idle sleep conditions. 

  **NOTE:** Upon creation, a scheduler object is **enabled**. 

* ##### void resume()
```cpp
void resume();
```
Resumes scheduling (following the previous pause directive). 

  **NOTE:** `pause`/`resume` stop the execution of callback methods (and StatusRequest objects), but still evaluate sleep conditions and put microcontroller to sleep if this feature is enabled.

* ##### void pause()
```cpp
void pause();
```
Pauses scheduling (following the previous resume directive). 

  **NOTE:** `pause`/`resume` stop the execution of callback methods (and StatusRequest objects), but still evaluate sleep conditions and put microcontroller to sleep if this feature is enabled.

* ##### bool isEnabled()
```cpp
bool isEnabled();
```
Returns `true` if the scheduler is enabled, and `false` after `disable()`. Only `enable()` and `disable()` change this value. `pause()`, `resume()` and the internal state returned by `getState()` do not. Available from v4.1.0.

* ##### _task_scheduler_state_t getState()
```cpp
_task_scheduler_state_t getState();
```
Returns the internal state of the scheduler. Use it for diagnostics. Available from v4.1.0. The values are:

  * `TASK_SCHED_IDLE` - the scheduler is not inside `execute()` and no change of the task chain is in progress
  * `TASK_SCHED_RUNNING` - the scheduler is inside `execute()`
  * `TASK_SCHED_MODIFYING` - `addTask()`, `deleteTask()`, `enableAll()`, `disableAll()` or `startNow()` is changing the task chain

---
#### TASK PRIORITY:
* ##### void setHighPriorityScheduler(Scheduler* aScheduler)
```cpp
void setHighPriorityScheduler(Scheduler* aScheduler);
```
If library is compiled with `_TASK_PRIORITY` enabled, this method associates current scheduler with a higher priority scheduler.     
If compiled with `_TASK_SLEEP_ON_IDLE_RUN`, the higher priority scheduler is not allowed to sleep; the base scheduler performs the idle sleep (see `allowSleep()`).

**NOTE:** Only one `execute()` method needs to be explicitly called in the main `loop()`. That is the execute method of base priority scheduler. All higher priority schedulers are called by the base priority scheduler.

* ##### static Scheduler& currentScheduler()
```cpp
static Scheduler& currentScheduler();
```
If library is compiled with `_TASK_PRIORITY` enabled, this method returns reference to a scheduler, which invoked current task.   

  **NOTE: Please refer to examples 11 and 12 for illustration of Task Priority functionality**

---
#### CPU LOAD MONITORING:
CPU load monitoring methods are available only when the library is compiled with `_TASK_TIMECRITICAL` option. It allows assessing how much CPU time is spent scheduling the tasks and how much time is spent in IDLE sleep mode. Compared to a total CPU time since the last reset of the statistics engine, you can assess how much processing power you still have available (or not) for your tasks. 

Generally **CPU Load Total = CPU Load Cycle + CPU Load Idle + Other productive work**

**Other productive work** includes time spent in callback methods and other OS related tasks (WiFi stack, Serial communications, etc.)

* ##### void cpuLoadReset()
```cpp
void cpuLoadReset();
```
This method resets the CPU monitoring variables to their initial values and restarts CPU load monitoring. 

**NOTE:**  All statistics are presented in microseconds using `micros()` method. Because `micros()` is `unsigned long`, it rolls over (resets to 0) approximately every 72 minutes. It is necessary to call `cpuLoadReset()` once every hour or so to reset statistics collection. Otherwise, after 72 minutes, the statistics will change drastically and will present incorrect information. 

* ##### unsigned long getCpuLoadCycle()
```cpp
unsigned long getCpuLoadCycle();
```
This method returns a number of microseconds spent in _scheduling overhead_ since the last reset of CPU load statistics. This number does not include the runtime of the callback methods - just the time spent by a scheduler in preparation and post-processing of the task scheduling. 

* ##### unsigned long getCpuLoadIdle()
```cpp
unsigned long getCpuLoadIdle();
```
This method returns a number of microseconds spent in _IDLE Sleep_ mode since the last reset of CPU load statistics. If IDLE sleep is not supported (i.e., esp8266 or esp32) then a number of microseconds in the delay method is used (delay while yielding to the WiFi stack processing). 

* ##### unsigned long getCpuLoadTotal()
```cpp
unsigned long getCpuLoadTotal();
```
This method returns a total number of microseconds since the last reset of CPU load statistics. This number is important for determination of relative time spent in idle vs. processing mode.  

---
* #### CONSTANTS
**`TASK_SECOND`** (`1.000` millis or `1.000.000` micros) Task interval of 1 second  
**`TASK_MINUTE`** (`60.000` millis or `60.000.000` micros) Task interval of 1 minute  
**`TASK_HOUR`** (`3.600.000` millis or `3.600.000.000` micros) Task interval of 1 hour  
**`TASK_FOREVER`** (`-1`) Task number of iterations for the infinite number of iterations  
**`TASK_ONCE`** (`1`) Task single iteration  
**`TASK_IMMEDIATE`** (`0`) Task interval for immediate execution   
**`_TASK_ESP8266_DLY_THRESHOLD`** (200L)   
**`_TASK_ESP32_DLY_THRESHOLD`** (200L) idle sleep threshold value for ESP chips. If one pass through the scheduler takes less than a threshold value, a one millisecond delay (and yield to the OS) is invoked. 
