# Welcome to the TaskScheduler wiki!
## Task Scheduler
**Cooperative multitasking for Arduino microcontrollers**  
**Version 2.2.1: 2016-12-20**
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

Scheduling overhead: between `15` and `18` microseconds per scheduling pass (Arduino UNO rev 3 @ `16MHz` clock, single scheduler w/o prioritization)  

**TaskScheduler** was tested on the following platforms:  
* Arduino Uno R3  
* Arduino Nano  
* Arduino Micro  
* ATtiny85  
* ESP8266 (Node MCU v2.0)  
---
### Table Of Content:
1. [**Task**](https://github.com/arkhipenko/TaskScheduler/wiki/Task) 
   * [Task](https://github.com/arkhipenko/TaskScheduler/wiki/Task#tasks)
      * [Tasks](https://github.com/arkhipenko/TaskScheduler/wiki/#tasks)
      * [Schedulers](https://github.com/arkhipenko/TaskScheduler/wiki/#schedulers)
      * [TaskScheduler](https://github.com/arkhipenko/TaskScheduler/wiki/#taskscheduler)
   * [Compile parameters.](https://github.com/arkhipenko/TaskScheduler/wiki/#compile-parameters-1)
   * [Task priority and cooperative multitasking.](https://github.com/arkhipenko/TaskScheduler/wiki/#task-priority-and-cooperative-multitasking-1)  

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
      * [Constants](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler#constants)
3. **Implementation scenarios and ideas**
   * Event driven programming
   * **"Native"** support for finite state machine
   * Multiple possible callbacks for task
   * Interrup-driven execution support
   * Using `onEnable` and `onDisable` methods
   * Using status request objects
   * Using local task storage pointer
   * Enabling task prioritization
4. **Futher information**  
   Please refer to examples, provided with `TaskScheduler` package for further information and implementation options.

   Real time examples of `TaskScheduler` are available here:
      1.	http://www.instructables.com/id/APIS-Automated-Plant-Irrigation-System/
      2.	http://www.instructables.com/id/Wave-your-hand-to-control-OWI-Robotic-Arm-no-strin/
      3.	http://www.instructables.com/id/Arduino-Nano-based-Hexbug-Scarab-Robotic-Spider

***  
Big Thank you for **Doanh Văn Lương** (aka [tarzan115](https://github.com/tarzan115)) for creating this wiki based on my documentation!   
I always wanted to do it, and always did not find the time.   
This unsolicited help is greatly appreciated!   