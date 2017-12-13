# API DOCUMENTATION
## TASKS
#### CREATION
* Task()
* Task(unsigned long aInterval, long aIterations, void (*aCallback)(), Scheduler* aScheduler, bool aEnable, bool (*aOnEnable)(), void (*aOnDisable)())
* Task(unsigned long aInterval, long aIterations, TaskCallback aCallback, Scheduler* aScheduler, bool aEnable, TaskOnEnable aOnEnable, TaskOnDisable aOnDisable)
* Task(void (*aCallback)(), Scheduler* aScheduler, bool (*aOnEnable)(), void (*aOnDisable)())
#### INFORMATION
* bool isEnabled()
* unsigned long getInterval()
* long getIterations()
* long getStartDelay()
* long getOverrun()
* unsigned long getRunCounter()
* bool isFirstIteration()
* bool isLastIteration()
#### CONTROL:
* void enable()
* bool enableIfNot()
* void delay()
* void forceNextIteration()
* void enableDelayed()
* void enableDelayed (unsigned long aDelay)
* void restart()
* void restartDelayed (unsigned long aDelay)
* bool disable()
* void set(unsigned long aInterval, long aIterations, void (*aCallback)() , bool (*aOnEnable)() , void (*aOnDisable)())
* void setInterval (unsigned long aInterval)
* void setIterations (long aIterations)
* void setCallback (void (*aCallback)())
* void setOnEnable (bool (*aCallback)())
* void setOnDisable (void (*aCallback)())
* void yield(void (*aCallback)())
* void yieldOnce(void (*aCallback)())
#### STATUS REQUEST METHODS:
* void waitFor(StatusRequest* aStatusRequest, unsigned long aInterval = 0, long aIterations = 1)
* void waitForDelayed(StatusRequest* aStatusRequest, unsigned long aInterval = 0, long aIterations = 1)
* StatusRequest* getStatusRequest()
* StatusRequest* getInternalStatusRequest()
#### TASK ID, CONTROL POINTS METHODS:
* void setId(unsigned int aID)
* unsigned int getId()
* void setControlPoint (unsigned int aPoint)
* unsigned int getControlPoint()
#### LOCAL TASK STORAGE METHODS:
* void setLtsPointer(void *aPtr)
* void *getLtsPointer()

---

#### CREATION
* ##### Task()
```cpp
Task();
```
Default constructor.  
Takes no parameters and creates a task that could be scheduled to run at every scheduling pass indefinitely, but does not have a callback method defined, so no code execution will actually take place.  
All tasks are created `disabled` by default.

* ##### Task(unsigned long aInterval, long aIterations, void (*aCallback)(), Scheduler* aScheduler, bool aEnable, bool (*aOnEnable)(), void (*aOnDisable)())
```cpp
Task(unsigned long aInterval, long aIterations, void (*aCallback)(), Scheduler* aScheduler, bool aEnable, bool (*aOnEnable)(), void (*aOnDisable)());
// OR
Task(unsigned long aInterval, long aIterations, TaskCallback aCallback, Scheduler* aScheduler, bool aEnable, TaskOnEnable aOnEnable, TaskOnDisable aOnDisable);
```
Constructor with parameters.  
Creates a task that is scheduled to run every <`aInterval`> milliseconds, <`aIterations`> times, executing <`aCallback`> method on every pass.  
1. `aInterval` is in `milliseconds` (or `microseconds`) (`default = 0`)  
2. `aIteration` in number of times, `-1` for indefinite execution (`default = -1`)  
**Note:** Tasks do not remember the number of iteration set initially. After the iterations are done, internal iteration counter is `0`. If you need to perform another set of iterations, you need to set the number of iterations again.
**Note:** Tasks which performed all their iterations remain active. 3. aCallback is a pointer to a void callback method without parameters (default = NULL) 4. aScheduler – optional reference to existing scheduler. If supplied (not NULL) this task will be appended to the task chain of the current scheduler). (default = NULL) 5. aEnable – optional. Value of true will create task enabled. (default = false) 6. aOnEnable is a pointer to a bool callback method without parameters, invoked when task is enabled. If OnEnable method returns true, task is enabled. If OnEnable method return false, task remains disabled (default = NULL) 7. aOnDisable is a pointer to a void callback method without parameters, invoked when task is disabled (default = NULL)
All tasks are created disabled by default (unless aEnable = true). You have to explicitly enable the task for execution.
NOTE: OnEnable callback method is called immediately when task is enabled, which could be well ahead of the scheduled execution time of the task. Please bear that in mind – other tasks, hardware, serial interface may not even be initialized yet. It is always advisable to explicitly enable tasks with OnEnable methods after all initialization methods completed (e.g., at the end of setup() method) 
Enabled task is scheduled for execution as soon as the Scheduler's execute() methods gets control. In order to delay first run of the task, use enableDelayed or delay method (for enabled tasks) method.

* Task(void (*aCallback)(), Scheduler* aScheduler, bool (*aOnEnable)(), void (*aOnDisable)())
#### INFORMATION
* bool isEnabled()
* unsigned long getInterval()
* long getIterations()
* long getStartDelay()
* long getOverrun()
* unsigned long getRunCounter()
* bool isFirstIteration()
* bool isLastIteration()
#### CONTROL:
* void enable()
* bool enableIfNot()
* void delay()
* void forceNextIteration()
* void enableDelayed()
* void enableDelayed (unsigned long aDelay)
* void restart()
* void restartDelayed (unsigned long aDelay)
* bool disable()
* void set(unsigned long aInterval, long aIterations, void (*aCallback)() , bool (*aOnEnable)() , void (*aOnDisable)())
* void setInterval (unsigned long aInterval)
* void setIterations (long aIterations)
* void setCallback (void (*aCallback)())
* void setOnEnable (bool (*aCallback)())
* void setOnDisable (void (*aCallback)())
* void yield(void (*aCallback)())
* void yieldOnce(void (*aCallback)())
#### STATUS REQUEST METHODS:
* void waitFor(StatusRequest* aStatusRequest, unsigned long aInterval = 0, long aIterations = 1)
* void waitForDelayed(StatusRequest* aStatusRequest, unsigned long aInterval = 0, long aIterations = 1)
* StatusRequest* getStatusRequest()
* StatusRequest* getInternalStatusRequest()
#### TASK ID, CONTROL POINTS METHODS:
* void setId(unsigned int aID)
* unsigned int getId()
* void setControlPoint (unsigned int aPoint)
* unsigned int getControlPoint()
#### LOCAL TASK STORAGE METHODS:
* void setLtsPointer(void *aPtr)
* void *getLtsPointer()