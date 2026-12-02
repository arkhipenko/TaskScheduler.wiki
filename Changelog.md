# TaskScheduler
### Changelog:
   * #### v4.1.2:
     _2026-12-02:_
      * bug fix: on ESP32, `_TASK_NON_ARDUINO` with `_TASK_ISR_SUPPORT` did not compile (`IRAM_ATTR` was undefined) unless `_TASK_SLEEP_ON_IDLE_RUN` was also set. `IRAM_ATTR` is defined in `esp_attr.h`, which `Arduino.h` includes. The library now includes `esp_attr.h` itself.
      * examples: example 29 has a second build environment, `esp32dev_isr`, with `_TASK_ISR_SUPPORT` and without `_TASK_SLEEP_ON_IDLE_RUN`. CI builds it.

   * #### v4.1.1:
     _2026-10-21:_
      * bug fix: `_TASK_NON_ARDUINO` in a split build (`_TASK_HEADER_AND_CPP`). The time and yield hooks were declared `static`, so `TaskScheduler.cpp` could not use the user's definitions, and newer compilers (GCC 14, PlatformIO `espressif32` 8.0.0) fail to link example 29. In a split build the hooks now have external linkage: define them, not `static`, in any one source file. Header-only builds are unchanged.
      * documentation: corrected the doxygen of both `requestAction()` overloads: field and constant names, initialization of the `generation` field, return values and request lifetime. Comments only, no code change.
      * examples: tasks enabled when they are created no longer "catch up" on the time spent in a long `setup()`. Examples 00, 07, 27, 29, 30 and the template now call `startNow()` at the end of `setup()` ([#214](https://github.com/arkhipenko/TaskScheduler/issues/214)).
      * examples: Blink "Approach 5" renamed "Time-Offset Autonomous Tasks" ([#215](https://github.com/arkhipenko/TaskScheduler/issues/215)).
      * examples: example 30 builds with Arduino-ESP32 core 3.x (new hardware timer API) as well as core 2.x.
      * tests: startup catch-up regression tests, and a non-Arduino split build test.

   * #### v4.1.0:
     _2026-04-18:_
      * breaking: the Scheduler's private `iEnabled` boolean lock is replaced by a three-valued state enum `_task_scheduler_state_t` (`TASK_SCHED_IDLE` / `TASK_SCHED_RUNNING` / `TASK_SCHED_MODIFYING`) plus a separate `iUserDisabled` flag. Code that read `scheduler.iEnabled` directly (only possible under `_TASK_DEBUG`) must switch to `isEnabled()` or `getState()`.
      * feature: added public `Scheduler::isEnabled()` and `Scheduler::getState()` introspection methods.
      * feature (`_TASK_THREAD_SAFE`): Task and StatusRequest carry a 16-bit generation counter that is stamped into each queued `_task_request_t`. `processRequests()` skips requests whose target was destroyed between enqueue and dequeue. This is a best-effort guard: the target's memory must still be readable at dequeue time.
      * breaking (`_TASK_THREAD_SAFE`): `_task_request_t` gains a `generation` field. User-supplied queue implementations that serialize the struct must be recompiled.

     _2026-09-26:_
      * bug fix (`_TASK_OO_CALLBACKS`): a scheduling pass is idle only if no `Callback()` returned `true` (previously the last invoked task decided). `getInvokedTasks()` now counts OO callbacks (it always returned 0).
      * bug fix (`_TASK_STATUS_REQUEST`): `cancel()` completes the internal StatusRequest with `TASK_SR_CANCEL`, as documented (it used `TASK_SR_ABORT`). Tasks waiting on a canceled task now run instead of being aborted.
      * bug fix (`_TASK_SELF_DESTRUCT`): the StatusRequest-only Task constructor left the self-destruct flag uninitialized.
      * bug fix: `setIntervalNodelay(..., TASK_INTERVAL_RECALC)` could wrap the pending delay and stall the task for about 49.7 days. The pending delay is now clamped at 0, which makes the task due immediately.
      * bug fix (`_TASK_TICKLESS` + `_TASK_TIMEOUT`): a task without a timeout made `getNextRun()` return 0. The timeout-aware estimate is corrected, and the next-run calculation now survives a `millis()`/`micros()` rollover.
      * bug fix (`_TASK_SLEEP_ON_IDLE_RUN` + `_TASK_PRIORITY`): no scheduler slept when a higher priority scheduler was constructed after the base scheduler (as in examples 11 and 12). The base scheduler now takes over the sleep role from its higher priority layers.
      * bug fix: deleting a task inside its own `OnDisable` method caused a use-after-free.
      * bug fix: added a `Scheduler` destructor. It detaches the remaining tasks, so their destructors no longer use a destroyed scheduler. `Scheduler` objects are no longer copyable.
      * bug fix: `setIntervalNodelay()` options now behave as documented. `TASK_INTERVAL_KEEP` keeps the already scheduled next run and applies the new interval from the run after that (it used to move the next run as well). `TASK_INTERVAL_RESET` restarts the schedule from now (it used to keep the previous run as the reference point).

   * #### v4.0.8:
     _2026-04-20:_
      * bug fix: `Scheduler::currentTask()` failed to compile under `_TASK_OO_CALLBACKS` because the static `Task sDummy` sentinel introduced in v4.0.7 cannot be instantiated (`Task` is abstract when OO callbacks are enabled -- `Callback()` is pure virtual). Replaced with a local concrete subclass that stubs out `Callback()` in OO mode; function-pointer mode path is unchanged.
      * example: `Scheduler_example21_OO_Callbacks` -- silenced signed/unsigned compare warning in `SuperSensor::measurementReady()` by casting `iDelay` to `unsigned long`.

   * #### v4.0.7:
     _2026-04-17:_
      * feature: deprecated `currentTask()` now returns a safe sentinel instead of crashing when called outside a task callback (`iCurrent == NULL`)
      * feature: added `getChainLength()` method to Scheduler -- returns the number of tasks in the chain at any time, without requiring an `execute()` pass. Maintained via O(1) counter in `addTask`/`deleteTask`.

   * #### v4.0.6:
     _2026-04-17:_
      * bug fix: thread-safe `setSelfDestruct` request called wrong function (`setSchedulingOption` instead of `setSelfDestruct`)
      * bug fix: NULL pointer dereference in `disable()` when `iScheduler` is NULL (triggered when a still-enabled task is removed via `deleteTask` then destroyed)
      * bug fix: dangling pointer in `disableAll()` and `enableAll()` -- applied the same `iNextExecute` pattern used in `execute()` to protect against callbacks that destroy the next task in the chain
      * bug fix: missing NULL check on `iStatusRequest` in `execute()` status request handling -- could crash if waiting flag was set but no `StatusRequest` assigned
      * added NULL safety to `currentLts()` and `isOverrun()` public API methods
      * initialized `iActiveTasks`/`iTotalTasks`/`iInvokedTasks` in `Scheduler::init()`
      * clarified assignment-in-condition in `StatusRequest::signal()`
      * added documentation comments for known limitations: thread-safe request pointer lifetime, `millis()` rollover in tickless mode, signed overflow in overrun calculations, `execute()` re-entrancy, pointer truncation on >32-bit targets

   * #### v4.0.5:
     _2026-04-16:_
      * bug fix: use-after-free in `Scheduler::execute()` when a callback destroys the next task in the chain (e.g. painlessMesh `BufferedConnection` teardown). Promoted `nextTask` to scheduler member `iNextExecute` so `deleteTask()` can advance it before the memory is freed.

   * #### v4.0.4:
     _2025-11-15:_
      * bug: set callbacks should not be available for `_TASK_OO_CALLBACKS` mode

   * #### v4.0.3:
     _2025-11-02:_
      * bug: next execution time with `_TASK_TICKLESS` did not take task timeout into account

   * #### v4.0.2:
     _2025-10-00:_
      * added unit test for `_TASK_THREAD_SAFE` functionality

   * #### v4.0.1:
     _2025-10-07:_
      * bug: removed leftover iMutex variable
      * added example30: `_TASK_THREAD_SAFE`

   * #### v4.0.0:
     _2025-09-21:_
     * feature: added `setIntervalNodelay()` method to dynamically adjust current interval
     * bug: conditional compile options missing from *.hpp files (Adafruit support)
     * feature: `_TASK_TICKLESS` - support for tickless execution under FreeRTOS
     * feature: `_TASK_DO_NOT_YIELD` - ability to disable yield() in execute() method
     * feature: `_TASK_TICKLES`S - change in approach for backward compatibility
     * feature: added scheduler stats for total/active/invoked tasks for each pass
     * bug: (git PR #180): the variables tStart and tFinish are required if sleep support is enabled, independent of `_TASK_TIMECRITICAL`. However, they were guarded by `_TASK_TIMECRITICAL` as well
     * bug: (git PR #181): delete manually disabled tasks with self-destruct flag
     * bug: (git PR #182): correct deletion of self-destruct 'current' task in `disableAll()`
     * updated volatile compound statements after C++20 deprecated compound assignment on volatiles
     * `_TASK_ISR_SUPPORT` compile option (espressif chips only) - allow placing a few control methods into IRAM to be used in ISRs
     * **MAJOR UPDATE for use in pre-emptive environments (FreeRTOS or Zephyr)**
     * `_TASK_DEFINE_MILLIS` - deprecated
     * `_TASK_EXTERNAL_TIME` - deprecated
     * New `_TASK_NON_ARDUINO` - does not include "Arduino.h"
     * New `_TASK_HEADER_AND_CPP` - enables compilation of `TaskScheduler.cpp` (non Arduino IDE use)
     * Major rework of the `_TASK_THREAD_SAFE` approach.
     * feature: allow `_TASK_STD_FUNCTION` for all platforms
     * feature: allow `_TASK_DO_NOT_YIELD` for all platforms
     * bug: incorrect behavior of the `StatusRequest` timeout functionality due toan  uninitialized timeout variable
     * update: added Doxygen comments to all methods and variables
     * update: added a number of compile and unit tests for CI/CD

   * #### v3.8.5:
     _2024-06-17:_
     * updated volatile compound statements after C++20 deprecated compound assignment on volatiles
     * v3.8.5 released

   * #### v3.8.4: (testing branch)
     _2024-01-13:_
     * bug: (git PR #180): the variables tStart and tFinish are required if sleep support is enabled, independent of `_TASK_TIMECRITICAL`. however, they were guarded by `_TASK_TIMECRITICAL` as well.
     * bug: (git PR #181): delete manually disable tasks with self-destruct flag
     * bug: (git PR #182): correct deletion of self-destruct 'current' task in `disableAll()`

   * #### v3.8.3: (testing branch)
     _2023-09-29:_
     * feature: `_TASK_TICKLESS` - change in approach for backwards compatibility
     * feature: added scheduler stats for total/active/invoked tasks per each pass

   * #### v3.8.2: (testing branch)
     _2023-09-27:_
     * feature: `_TASK_TICKLESS` - support for tickless execution under FreeRTOS
     * feature: `_TASK_DO_NOT_YIELD` - ability to disable yield() in execute() method

   * #### v3.8.1: (testing branch)
     _2023-05-11:_
     * bug: conditional compile options missing from *.hpp files (Adafruit support) 

   * #### v3.8.0: (testing branch)
     _2023-01-24:_
     * feature: added `setIntervalNodelay()` method to dynamically adjust current interval 

   * #### v3.7.0:
     _2022-10-04:_
     * feature: added ability for Task to "self-destruct" on disable. Useful for dynamic task management. Added updated example 19 for this functionality. Updated the Sketch Template. (Thanks, https://github.com/vortigont for the idea).

   * #### v3.6.2:
     _2022-10-04:_
     * feature: added TScheduler.hpp and TSchedulerDeclarations.hpp - a workaround for conflicting declarations (e.g., nRF52840 using Adafruit Core) using namespace TS (credit: https://github.com/vortigont)

   * #### v3.6.1:
     _2022-06-28:_
     * bug fix: Internal Status Request of the canceled and aborted tasks complete with respective error code 
     * feature: TASK_SR_ABORT code causes Tasks waiting on this Status Request to be aborted as well

   * #### v3.6.0:
     _2021-12-17:_
     * feature: added `_TASK_THREAD_SAFE` compile option for instances of TaskScheduler running under preemptive schedulers like FreeRTOS. Under certain conditions, task scheduling was adversely affected and led to unexpected results. Enabling `_TASK_THREAD_SAFE` compile option eliminates such occurrences. 
     * feature: added `adjust` method to `Task` object. `adjust(int32_t delta)` moves the entire schedule forward (positive `delta`) or backward (negative `delta`) by that many milliseconds (microseconds). This is helpful if for some reason you need to adjust the "start" time of scheduling to align with RTC "zero" seconds (for instance) or postpone one task while the other task is running. 
     * feature: added example 27 demonstrating how to use TaskScheduler in PlatformIO projects. 

   * #### v3.4.0:
     _2021-09-24:_
     * feature: `enable`, `disable`, `pause` and `resume` methods to `Scheduler` object.
     * added ability to provide `external_millis` and `external_micros` methods for alternative time calculations

   * #### v3.3.0:
     _2021-05-27:_
     * feature: timeout functionality extended to StatusRequest objects.
     * various bug fixes.

   * #### v3.2.2:
     _2020-12-26:_
     * feature: cancel() and abort() methods. 
     * feature: enable(), restart() and waitFor() method varieities return **true** if task was actually enabled, and **false** otherwise. 
     * various bug fixes.

   * #### v3.2.0:
     _2020-09-16:_
     * feature: scheduling options with priority for original schedule, original schedule without "catch-up", and interval (see Issue #103) for explanations.
     * update: non-Avr power-saving features are now available with the premium license only via [xs:code](https://xscode.com/arkhipenko/TaskScheduler)

   * #### v3.1.6:
     _2020-05-14:_
     * bug fix: deleteTask and addTask should check task ownership first (Issue #97)
     * feature: implemented light sleep for esp32

   * #### v3.1.4:
     _2020-02-22:_
     * bug fix: bug: get rid of unnecessary compiler warnings
     * feature: access to the task chain with _TASK_EXPOSE_CHAIN compile option

   * #### v3.1.3:
     _2020-01-30:_
     * bug fix: _TASK_DEFINE_MILLIS to force forward definition of millis and micros. Not defined by default.

     _2020-02-16:_
     * bug fix: bug fix: add 'virtual' to the Task destructor definition.

   * #### v3.1.2:
     _2020-01-17:_
     * bug fix: corrected external forward definitions for millis() and micros() per [Issue 84](https://github.com/arkhipenko/TaskScheduler/issues/84).

   * #### v3.1.1:
     _2020-01-09:_
     * Feature: added 4 cpu load monitoring methods for _TASK_TIMECRITICAL compilation option. Ability to define idle sleep threshold for ESP chips. Please see [example #24](https://github.com/arkhipenko/TaskScheduler/tree/testing/examples/Scheduler_example24_CPU_LOAD)

   * #### v3.1.0 (testing):
     _2020-01-07:_
     * Feature: added 4 cpu load monitoring methods for _TASK_TIMECRITICAL compilation option. Please see [example #24](https://github.com/arkhipenko/TaskScheduler/tree/testing/examples/Scheduler_example24_CPU_LOAD)

   * #### v3.0.3 (testing):
     _2019-06-11:_
     * Feature: custom sleep callback method: `setSleepMethod()` - ability to dynamically control idle sleep for various microcontrollers. Please see [example #23](https://github.com/arkhipenko/TaskScheduler/tree/testing/examples/Scheduler_example23_IDLE_Callback)
     * Feature: idle Sleep support for MSP430 and MSP432 boards
     * Officially discontinued support for offile documentation in favor of updating the Wiki pages.

   * #### v3.0.2:
     _2018-11-11:_
     * Bug: default constructor is ambiguous when Status Request objects are enabled (github issue #65 & #68)
     * Support for STM32F1 boards (including IDLE Sleep)

   * #### v3.0.1:
     _2018-11-09:_
     * Bug: task deleted from the execution chain cannot be added back (github issue #67)
     * Sketch template

   * #### v3.0.0:
     _2018-03-15:_
     * **Major Release:** Support for dynamic callback methods binding via compilation parameter _TASK_OO_CALLBACKS

   * #### v2.6.1:
     _2018-02-13:_
     * Bug: Support for task self-destruction in the OnDisable method
     * Example 19: dynamic task creation and destruction.

     _2018-03-14:_
     * Bug: high level scheduler ignored if lower level chain is empty
     * Example 20: use of local task storage to work with task-specific class objects
   
   * #### v2.6.0:
     * *2018-01-30* - `_TASK_TIMEOUT` compilation directive: Task overall timeout functionality
     * *2018-01-30* - Support for `ESP32`
                (Contributed by [Marco Tombesi](https://github.com/baggior))
   
   * #### v2.5.2:
     * *2018-01-09* - `_TASK_INLINE` compilation directive making all methods declared `inline` (issue [#42](https://github.com/arkhipenko/TaskScheduler/issues/42))
   * #### v2.5.1:  
     * *2018-01-06* - support for IDLE sleep mode for Teensy boards (tested on Teensy 3.5)
   * #### v2.5.0:  
      * *2017-04-27* - added optional support for `std::functions` via `_TASK_STD_FUNCTION`. (Contributed by [Edwin van Leeuwen](https://github.com/BlackEdder))
      * *2017-08-30* - add `_TASK_DEBUG` making all methods and variables public *FOR DEBUGGING PURPOSES ONLY!*  
                                             **USE AT YOUR OWN RISK**  
      * *2017-08-30* - bug fix: `Scheduler::addTask()` checks if task is already part of an execution chain (issue [#37](https://github.com/arkhipenko/TaskScheduler/issues/37))  
      * *2017-08-30* - support for multi-tab sketches. (Contributed by [Adam Ryczkowski](https://github.com/adamryczkowski))  
   
   * #### v2.4.0:  
      * *2017-04-27:*
         * added destructor to the Task class to ensure tasks are disables and taken off the execution chain  
         * upon destruction. (Contributed by [Edwin van Leeuwen](https://github.com/BlackEdder))

   * #### v2.3.0:
      * *2017-02-24* - new `timeUntilNextIteration()` method within Scheduler class - inquire when a particlar task is 
                 scheduled to run next time
				 
   * #### v2.2.1:
      * *2016-11-30* - inlined constructors. Added `yield()` and `yieldOnce()` functions to easily break down and  chain back together long running callback methods  
      * *2016-12-16*:  
         * added `getCount()` to StatusRequest objects, made every task StatusRequest enabled.  
         * Internal StatusRequest objects are accessible via `getInternalStatusRequest()` method. 

   * #### v2.2.0:
      * *2016-11-17* - all methods made `inline` to support inclusion of `TaskSchedule.h` file into other header files

   * #### v2.1.0:
      * *2016-02-01* - support for microsecond resolution  
      * *2016-02-02* - added Scheduler baseline start time reset method: `startNow()`

   * #### v2.0.1:
      * *2016-01-02* - bug fix: issue [#11](https://github.com/arkhipenko/TaskScheduler/issues/11) Xtensa compiler (esp8266): Declaration of constructor does not match implementation

   * #### v2.0.0:
      * *2015-12-22* - `_TASK_PRIORITY` - support for layered task prioritization

   * #### v1.9.2:
      * *2015-11-28* - `_TASK_ROLLOVER_FIX` is deprecated (not necessary)  
      * *2015-12-16* - bug fixes: automatic millis rollover support for delay methods  
      * *2015-12-17* - new method for `_TASK_TIMECRITICAL` option: `getStartDelay()`

   * #### v1.9.0:
      * *2015-11-24* - packed three byte-long status variables into one byte-long bit array structure data type - saving 2 bytes per each task instance

   * #### v1.8.5:
      * *2015-11-23* - bug fix: incorrect calculation of next task invocation in case callback changed the interval
      * *2015-11-23* - bug fix: `Task::set()` method calls `setInterval()` explicitly, therefore delaying the task in the same manner

   * #### v1.8.4:
      * *2015-11-15* - bug fix: Task alignment with `millis()` for scheduling purposes should be done after `OnEnable`, not before. Especially since `OnEnable` method can change the interval

   * #### v1.8.3:
      * *2015-11-05* - support for task activation on a status request with arbitrary interval and number of iterations (`0` and `1` are still default values)
      * *2015-11-05* - implement `waitForDelayed()` method to allow task activation on the status request completion delayed for one current interval
      * *2015-11-09* - added callback methods prototypes to all examples for `Arduino IDE 1.6.6` compatibility
      * *2015-11-14* - added several constants to be used as task parameters for readability (e.g, `TASK_FOREVER`, `TASK_SECOND`, etc.)
      * *2015-11-14* - significant optimization of the scheduler's execute loop, including `millis()` rollover fix option

   * #### v1.8.2:
      * *2015-10-27* - implement Local Task Storage Pointer (allow use of same callback code for different tasks)
      * *2015-10-27* - bug: `currentTask()` method returns incorrect Task reference if called within `OnEnable` and `OnDisable` methods
      * *2015-10-27* - protection against infinite loop in `OnEnable` (if `enable()` methods are called within `OnEnable`)
      * *2015-10-29* - new `currentLts()` method in the scheduler class returns current task's LTS pointer in one call

   * #### v1.8.1:
      * *2015-10-22* - implement Task id and control points to support identification of failure points for watchdog timer logging

   * #### v1.8.0:
      * *2015-10-13* - support for status request objects allowing tasks waiting on requests
      * *2015-10-13* - moved to a single header file to allow compilation control via #defines from the main sketch

   * #### v1.7.0:
      * *2015-10-08* - introduced callback run counter - callback functions can branch on the iteration number.
      * *2015-10-11* - `enableIfNot()` - enable a task only if it is not already enabled. Returns true if was already enabled, false if was disabled.
      * *2015-10-11* - `disable()` returns previous enable state (true if was enabled, false if was already disabled)
      * *2015-10-11* - introduced callback functions "on enable" and "on disable". On enable runs every time enable is called, on disable runs only if task was enabled
      * *2015-10-12* - new Task method: `forceNextIteration()` - makes next iteration happen immediately during the next pass regardless how much time is left

   * #### v1.6.0:
      * *2015-09-22* - revert back to having all tasks disable on last iteration.
      * *2015-09-22* - deprecated `disableOnLastIteration` method as a result
      * *2015-10-01* - made version numbers semver compliant (documentation only)

   * #### v1.5.1:
      * *2015-09-21* - bug fix: incorrect handling of active tasks via `set()` and `setIterations()`.
		 		 Thanks to **Hannes Morgenstern** for catching this one

   * #### v1.5.0:
      * *2015-09-20* - access to currently executing task (for callback functions)
      * *2015-09-20* - pass scheduler as a parameter to the task constructor to append the task to the end of the chain
      * *2015-09-20* - option to create a task already enabled

   * #### v1.4.1:
      * *2015-09-15* - more careful placement of AVR-specific includes for sleep functions (compatibility with DUE) sleep on idle run is no longer a default and should be explicitly compiled with `_TASK_SLEEP_ON_IDLE_RUN` defined

   * #### v1.0.0:
      * *2015-02-24* - Initial release
      * *2015-02-28* - added `delay()` and `disableOnLastIteration()` functions
      * *2015-03-25* - changed scheduler `execute()` function for a more precise delay calculation:
         1. Do not delay if any of the tasks ran (making request for immediate execution redundant)
         2. Delay is invoked only if none of the tasks ran
         3. Delay is based on the min anticipated wait until next task `_AND_` the runtime of execute function itself.
      * *2015-05-11* - added `restart()` and `restartDelayed()` functions to restart tasks which are on hold after running all iterations
      * *2015-05-19* - completely removed  delay from the scheduler since there are no power saving there. using `1` ms sleep instead