# Welcome to the TaskScheduler wiki!
***
## Task Scheduler
**Cooperative multitasking for Arduino microcontrollers**   

### New to TaskScheduler?
TaskScheduler lets one sketch do several jobs at the same time, with no `delay()` and no RTOS.

- Your program is a set of tasks. Each task has a callback function, an interval and a number of runs.
- The scheduler calls one callback at a time. A callback runs to its end. The scheduler never stops one callback to run another.
- What you get: data that tasks share cannot change in the middle of a callback. You need no locks and no separate stack for each task.
- What you pay: one slow callback delays all the other tasks. Each callback must return quickly.

### Quick start
Install the library: in the Arduino IDE open the Library Manager and search for `TaskScheduler`. With PlatformIO add `arkhipenko/TaskScheduler` to `lib_deps`.

```cpp
#include <TaskScheduler.h>

// Callback prototypes
void blinkCallback();
void printCallback();

Scheduler ts;

// A task: interval, number of runs, callback, scheduler, enabled
Task tBlink(500 * TASK_MILLISECOND, TASK_FOREVER, &blinkCallback, &ts, true);
Task tPrint(2 * TASK_SECOND,        TASK_FOREVER, &printCallback, &ts, true);

bool ledOn = false;

void blinkCallback() {
  ledOn = !ledOn;
  digitalWrite(LED_BUILTIN, ledOn ? HIGH : LOW);
}

void printCallback() {
  Serial.print(F("seconds since start: "));
  Serial.println(millis() / 1000);
}

void setup() {
  Serial.begin(115200);
  pinMode(LED_BUILTIN, OUTPUT);
  ts.startNow();                       // task timing starts here, at the end of setup()
}

void loop() {
  ts.execute();                        // the scheduler runs the tasks that are due
}
```

This sketch is in the library: [`Tutorial00_QuickStart`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial00_QuickStart).

### Learning path
1. [**Tutorials**](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials) - 12 common jobs, from two LEDs to a complete controller. Each one shows the usual solution, where it fails, and the same job with tasks.
2. [**Writing cooperative callbacks**](https://github.com/arkhipenko/TaskScheduler/wiki/Writing-cooperative-callbacks) - the rules for callbacks on one page.
3. [**Common mistakes**](https://github.com/arkhipenko/TaskScheduler/wiki/Common-mistakes) - when a sketch does not do what you expect.
4. [**Concept**](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling) and [**Compile options**](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options) - how the library works and which parts you can turn on.
5. [**API documentation**](https://github.com/arkhipenko/TaskScheduler/wiki/API-Documentation) - all methods.
6. [**TaskScheduler or an RTOS?**](https://github.com/arkhipenko/TaskScheduler/wiki/TaskScheduler-or-an-RTOS) - how to select the tool for a project.

### OVERVIEW:
A lightweight implementation of cooperative multitasking (task scheduling) supporting:  
1. Periodic task execution, with dynamic execution period in `milliseconds` (default) or `microseconds` (if explicitly enabled) – frequency of execution  
2. Number of iterations (limited or infinite number of iterations)  
3. Execution of tasks in predefined sequence  
4. Dynamic change of task execution parameters (frequency, number of iterations, callback methods)  
5. Power saving via entering **IDLE** sleep mode when tasks are not scheduled to run  
6. Support for event-driven task invocation via Status Request object  
7. Support for task IDs and Control Points for error handling and watchdog timer  
8. Support for Local Task Storage pointer (allowing use of same callback code for multiple tasks)  
9. Support for layered task prioritization  
10. Support for `std::functions`  
11. Support for overall task timeouts
12. Static and dynamic callback method binding
13. CPU load / idle statistics for time critical applications
14. Scheduling options with priority for original schedule (with and without catchup) and interval
15. Ability to pause/resume and enable/disable scheduling
16. Thread-safe scheduling while running under preemptive scheduler (i. e., FreeRTOS or Zephyr) via `_TASK_THREAD_SAFE` request queue
17. Tickless execution under FreeRTOS (`_TASK_TICKLESS`) - scheduler reports the next wake time so the RTOS can sleep until then
18. Optional placement of a few control methods in IRAM so they can be called from ISRs on espressif chips (`_TASK_ISR_SUPPORT`)
19. Non-Arduino builds (`_TASK_NON_ARDUINO`) and separate `.cpp` compilation (`_TASK_HEADER_AND_CPP`) for use outside the Arduino IDE
20. Per-pass scheduler statistics: total/active/invoked task counts, plus O(1) chain length

Scheduling overhead: between `15` and `18` microseconds per scheduling pass (Arduino UNO rev 3 @ `16MHz` clock, single scheduler w/o prioritization) 
 
Memory requirements: 46 bytes (plain vanilla), 57 bytes (IDLE sleep, WDT and LTS pointer support). Other options have similar memory footprints. 

**TaskScheduler** was tested on the following platforms:  
* Arduino Uno R3, Nano, Micro
* ATtiny85
* ESP8266, ESP32
* Teensy (tested on Teensy 3.5)
* nRF52 (tested on nRF52832)
* STM32 (tested on Mini USB STM32F103RCBT6 ARM Cortex-M3 leaflabs Leaf maple mini module F)
* MSP430 and MSP432 boards
* Raspberry Pi (requires external `Arduino.h` and `millis()` implementation)

---
![TaskScheduler process diagram](https://github.com/arkhipenko/TaskScheduler/raw/master/extras/TaskScheduler_html.png)
---
### Change log
Check the changes [here](https://github.com/arkhipenko/TaskScheduler/wiki/Changelog)

### Table Of Content:
1. [**Tutorials**](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials) - 12 tutorials from simple jobs to complex ones
2. [**Concept of Task and Cooperative Task Scheduling**](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling) 
   * [Task](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#task)
      * [Tasks](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#tasks)
      * [Schedulers](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#schedulers)
      * [TaskScheduler](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#taskscheduler)
   * [Task priority and cooperative multitasking.](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#task-priority-and-cooperative-multitasking-1)  
3. [**Compile options**](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options)
4. [**Writing cooperative callbacks**](https://github.com/arkhipenko/TaskScheduler/wiki/Writing-cooperative-callbacks)
5. [**Common mistakes**](https://github.com/arkhipenko/TaskScheduler/wiki/Common-mistakes)
6. [**Examples index**](https://github.com/arkhipenko/TaskScheduler/wiki/Examples-index)
7. [**TaskScheduler or an RTOS?**](https://github.com/arkhipenko/TaskScheduler/wiki/TaskScheduler-or-an-RTOS)
8. **API documentation** - [wiki reference](https://github.com/arkhipenko/TaskScheduler/wiki/API-Documentation) (the canonical source) or [Doxygen-generated reference](https://arkhipenko.github.io/ts) (parallel auto-generated view)
9. [**Implementation scenarios and ideas**](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas)  
   [1. Event driven programming](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#1-event-driven-programming)  
   [2. **"Native"** support for finite state machine](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#2-native-support-for-finite-state-machine)  
   [3. Multiple possible callbacks for task](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#3-multiple-possible-callbacks-for-task)  
   [4. Interrupt-driven execution support](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#4-interrupt-driven-execution-support)  
   [5. Using `onEnable` and `onDisable` methods](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#5-using-onenable-and-ondisable-methods)  
   [6. Using status request objects](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#6-using-status-request-objects)  
   [7. Using local task storage pointer](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#7-using-local-task-storage-pointer)  
   [8. Enabling task prioritization](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#8-enabling-task-prioritization)  
10. [**Creating TaskScheduler friendly libraries**](https://github.com/arkhipenko/TaskScheduler/wiki/Creating-TaskScheduler---friendly-libraries)
11. [**Using `_TASK_THREAD_SAFE` Compile Option**](https://github.com/arkhipenko/TaskScheduler/wiki/Using-_TASK_THREAD_SAFE-Compile-Option)
12. [**Changelog**](https://github.com/arkhipenko/TaskScheduler/wiki/Changelog)
13. **Further information**  
   Please refer to examples, provided with `TaskScheduler` package for further information and implementation options.

   Real time examples of `TaskScheduler` are available here:
      1.	[http://www.instructables.com/id/APIS-Automated-Plant-Irrigation-System/](http://www.instructables.com/id/APIS-Automated-Plant-Irrigation-System/)
      2.	[http://www.instructables.com/id/Wave-your-hand-to-control-OWI-Robotic-Arm-no-strin/](http://www.instructables.com/id/Wave-your-hand-to-control-OWI-Robotic-Arm-no-strin/)
      3.	[http://www.instructables.com/id/Arduino-Nano-based-Hexbug-Scarab-Robotic-Spider](http://www.instructables.com/id/Arduino-Nano-based-Hexbug-Scarab-Robotic-Spider)
      4.	[http://www.instructables.com/id/Interactive-Predator-Costume-With-Head-Tracking-Pl/](http://www.instructables.com/id/Interactive-Predator-Costume-With-Head-Tracking-Pl/)
      5.	[https://www.instructables.com/id/Portable-Party-Lights/](https://www.instructables.com/id/Portable-Party-Lights/)

***
### Thanks
Big Thank you to:    
   
**Doanh Văn Lương** (aka [tarzan115](https://github.com/tarzan115)) for creating this wiki based on my documentation! (I always wanted to do it, and always did not find the time.)   
   
And to **Uri Shaked** for creating [Wokwi](https://wokwi.com/) - an online Arduino learning platform and [TaskScheduler playground](https://wokwi.com/playground/task-scheduler).   
    
Check out other libraries: [Dictionary](https://github.com/arkhipenko/Dictionary), [EspBootstrap](https://github.com/arkhipenko/EspBootstrap), [AverageFilter](https://github.com/arkhipenko/AverageFilter), and [other](https://github.com/arkhipenko?tab=repositories).
