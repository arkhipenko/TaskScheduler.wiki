# Welcome to the TaskScheduler wiki!
***  
Big Thank you to:    
   
**Doanh Văn Lương** (aka [tarzan115](https://github.com/tarzan115)) for creating this wiki based on my documentation! (I always wanted to do it, and always did not find the time.)   
   
And to **Uri Shaked** for creating [Wokwi](https://wokwi.com/) - an online Arduino learning platform and [TaskScheduler playground](https://wokwi.com/playground/task-scheduler).   
    
Check out other libraries: [Dictionary](https://github.com/arkhipenko/Dictionary), [EspBootstrap](https://github.com/arkhipenko/EspBootstrap), [AverageFilter](https://github.com/arkhipenko/AverageFilter), and [other](https://github.com/arkhipenko?tab=repositories). 

***
## Task Scheduler
**Cooperative multitasking for Arduino microcontrollers**   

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
### New to TaskScheduler?
Start with the [**Tutorials**](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials): common jobs, the usual solution and where it fails, and the same job with tasks.

### Change log
Check the changes [here](https://github.com/arkhipenko/TaskScheduler/wiki/Changelog)

### Table Of Content:
1. [**Concept of Task and Cooperative Task Scheduling**](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling) 
   * [Task](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#task)
      * [Tasks](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#tasks)
      * [Schedulers](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#schedulers)
      * [TaskScheduler](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#taskscheduler)
   * [Compile parameters.](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#compile-parameters-1)
   * [Task priority and cooperative multitasking.](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#task-priority-and-cooperative-multitasking-1)  

2. **API documentation** - [wiki reference](https://github.com/arkhipenko/TaskScheduler/wiki/API-Documentation) (the canonical source) or [Doxygen-generated reference](https://arkhipenko.github.io/ts) (parallel auto-generated view)
3. [**Implementation scenarios and ideas**](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas)  
   [1. Event driven programming](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#1-event-driven-programming)  
   [2. **"Native"** support for finite state machine](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#2-native-support-for-finite-state-machine)  
   [3. Multiple possible callbacks for task](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#3-multiple-possible-callbacks-for-task)  
   [4. Interrupt-driven execution support](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#4-interrupt-driven-execution-support)  
   [5. Using `onEnable` and `onDisable` methods](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#5-using-onenable-and-ondisable-methods)  
   [6. Using status request objects](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#6-using-status-request-objects)  
   [7. Using local task storage pointer](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#7-using-local-task-storage-pointer)  
   [8. Enabling task prioritization](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas/#8-enabling-task-prioritization)  
4. **Futher information**  
   Please refer to examples, provided with `TaskScheduler` package for further information and implementation options.

   Real time examples of `TaskScheduler` are available here:
      1.	[http://www.instructables.com/id/APIS-Automated-Plant-Irrigation-System/](http://www.instructables.com/id/APIS-Automated-Plant-Irrigation-System/)
      2.	[http://www.instructables.com/id/Wave-your-hand-to-control-OWI-Robotic-Arm-no-strin/](http://www.instructables.com/id/Wave-your-hand-to-control-OWI-Robotic-Arm-no-strin/)
      3.	[http://www.instructables.com/id/Arduino-Nano-based-Hexbug-Scarab-Robotic-Spider](http://www.instructables.com/id/Arduino-Nano-based-Hexbug-Scarab-Robotic-Spider)
      4.	[http://www.instructables.com/id/Interactive-Predator-Costume-With-Head-Tracking-Pl/](http://www.instructables.com/id/Interactive-Predator-Costume-With-Head-Tracking-Pl/)
      5.	[https://www.instructables.com/id/Portable-Party-Lights/](https://www.instructables.com/id/Portable-Party-Lights/)
  