# Welcome to the TaskScheduler wiki!
***  
Big Thank you to:    
   
**Doanh Văn Lương** (aka [tarzan115](https://github.com/tarzan115)) for creating this wiki based on my documentation! (I always wanted to do it, and always did not find the time.)   
   
And to **Uri Shaked** for creating [Wokwi](https://wokwi.com/) - an online Arduino learning platform and [TaskScheduler playground](https://wokwi.com/playground/task-scheduler).   
    
Learn TaskScheduler by experimenting here: [Traffic Light with TaskScheduler](https://wokwi.com/u/task-scheduler/challenge-traffic-light)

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
10. Support for `std::functions` (`ESP8266` only)  
11. Support for overall task timeouts
12. Static and dynamic callback method binding
13. CPU load / idle statistics for time critical applications
14. Scheduling options with priority for original schedule (with and without catchup) and interval
15. Ability to pause/resume and enable/disable scheduling
16. Thread-safe scheduling while running under preemptive scheduler (i. e., FreeRTOS)

Scheduling overhead: between `15` and `18` microseconds per scheduling pass (Arduino UNO rev 3 @ `16MHz` clock, single scheduler w/o prioritization) 
 
Memory requirements: 46 bytes (plain vanilla), 57 bytes (IDLE sleep, WDT and LTS pointer support). Other options have similar memory footprints. 

**TaskScheduler** was tested on the following platforms:  
* Arduino Uno R3
* Arduino Nano
* Arduino Micro
* ATtiny85
* ESP8266 (Node MCU v2.0)
* ESP32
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
1. [**Concept of Task and Cooperative Task Scheduling**](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling) 
   * [Task](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#task)
      * [Tasks](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#tasks)
      * [Schedulers](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#schedulers)
      * [TaskScheduler](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#taskscheduler)
   * [Compile parameters.](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#compile-parameters-1)
   * [Task priority and cooperative multitasking.](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#task-priority-and-cooperative-multitasking-1)  

2. [**API documentation**](https://github.com/arkhipenko/TaskScheduler/wiki/API-Documentation)
   * [Task](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task)
      * [Creation](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task#creation)
      * [Information](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task#information)
      * [Control](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task#control)
      * [Status request methods](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task#status-request-methods)
      * [Task ID, Control points methods](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task#task-id-control-points-methods)
      * [Local task storage methods](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task#local-task-storage-methods)
   * [Status Request](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request)
      * [Creation](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request#creation)
   * [Task scheduler](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler)
      * [Creation](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler#creation)
      * [Task priority](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler#task-priority)
      * [CPU load monitoring](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler#cpu-load-monitoring-1)
      * [Constants](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler#constants)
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
  