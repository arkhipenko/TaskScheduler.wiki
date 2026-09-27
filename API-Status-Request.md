# [API DOCUMENTATION](https://github.com/arkhipenko/TaskScheduler/wiki/API-Documentation)
## STATUS REQUEST:
#### CREATION:
* [StatusRequest()](#statusrequest)
#### CONTROL:
* [void setWaiting(unsigned int aCount = 1)](#void-setwaitingunsigned-int-acount--1)
* [bool signal(int aStatus)](#bool-signalint-astatus)
* [bool signalComplete (int aStatus)](#bool-signalcomplete-int-astatus)
* [bool pending()](#bool-pending)
* [bool completed()](#bool-completed)
* [int getStatus()](#int-getstatus)
* [int getCount()](#int-getcount)
#### TIMEOUT:
* [void setTimeout(unsigned long aTimeout)](#void-settimeoutunsigned-long-atimeout)
* [unsigned long getTimeout()](#unsigned-long-gettimeout)
* [void resetTimeout()](#void-resettimeout)
* [long untilTimeout()](#long-untiltimeout)
#### [STATUS CODES:](#status-codes-1)


---
* ##### `StatusRequest()`
```cpp
StatusRequest();
```
Default constructor. 
Takes no parameters. Creates Status Request object, which is assigned a status of “completed” on creation.

* ##### `void setWaiting(unsigned int aCount = 1)`
```cpp
void setWaiting(unsigned int aCount = 1)
```
Activates Status Request object. By default each object is set to wait on one event only, however, if `aCount` is supplied, Status Request can wait on multiple events. For instance, `setWaiting(3)` will wait on three signals. An example could be waiting for completion of measurements from 3 sensors. 

* ##### `bool signal(int aStatus)`
```cpp
bool signal(int aStatus)
```
Signals completion of the event to the Status Request object, and passes a completion code, which could be interrogated later.  
**Note:** passing a **negative** status code to the status request object is considered reporting an error condition, and will complete the status request regardless of how many outstanding signals it is still waiting for.  
**Note:** only the latest status code is kept.


* ##### `bool signalComplete (int aStatus)`
```cpp
bool signalComplete (int aStatus)
```
Signals completion of **ALL** events to the Status Request object, and passes a completion code, which could be interrogated later. The status request completes regardless of how many events it is still waiting on. 

* ##### `bool pending()`
```cpp
bool pending()
```
Returns `true` if status request is still waiting for event or events to happen.

* ##### `bool completed()`
```cpp
bool completed()
```
Returns `true` if status request event has completed.

* ##### `int getStatus()`
```cpp
int getStatus()
```
Returns the status code passed to the status request object by the `signal()` and `signalComplete()` methods.  
Any **positive** number is considered a successful completion status.  
A `0` (zero) is considered a default successful completion status.  
Any **negative** number is considered an error code and unsuccessful completion of a request.

* ##### `int getCount()`
```cpp
int getCount()
```
Returns the count of events not yet completed. Typically by default a StatusRequest object only waits on 1 event. However, in the situations where a StatusRequest object is waiting on multiple events, a number of events **not yet completed** is returned by this method.

* ##### `void setTimeout(unsigned long aTimeout)`
```cpp
void setTimeout(unsigned long aTimeout)
```
Sets the timeout for this StatusRequest object. When enabled the activated StatusRequest object will complete with the code `TASK_SR_TIMEOUT` (-32768) if no other process calls its `signal()` or `signalComplete()` method before the timeout occurs. 

* ##### `unsigned long getTimeout()`
```cpp
unsigned long getTimeout()
```
Returns the timeout interval for the current StatusRequest object. This is the full original interval, not the remaining time. 

* ##### `void resetTimeout()`
```cpp
void resetTimeout()
```
Resets the current timeout counter to the original value. The timeout countdown starts from the beginning again. 

* ##### `long untilTimeout()`
```cpp
long untilTimeout()
```
Returns the number of milliseconds (microseconds) until timeout. The value could be negative if the timeout has already occurred.  


---
#### STATUS CODES:
StatusRequest completion codes are passed to `signal()` / `signalComplete()` and retrieved via `getStatus()`. Any positive value is treated as successful. The library defines the following reserved negative codes (see `TaskSchedulerDeclarations.h`):

| Constant | Value | Meaning |
| --- | ---: | --- |
| `TASK_SR_OK` | `0` | Default successful completion |
| `TASK_SR_ERROR` | `-1` | Generic error condition |
| `TASK_SR_CANCEL` | `-32766` | Completion triggered by `Task::cancel()`. Tasks waiting on this StatusRequest run and can examine the code. (v3.6.1; versions before v4.1.0 reported `TASK_SR_ABORT` instead) |
| `TASK_SR_ABORT` | `-32767` | Completion triggered by `Task::abort()`. Tasks waiting on this StatusRequest are themselves aborted. (v3.6.1) |
| `TASK_SR_TIMEOUT` | `-32768` | Completion forced by the StatusRequest's own timeout |

Application code should stay clear of this reserved range for its own status codes.
