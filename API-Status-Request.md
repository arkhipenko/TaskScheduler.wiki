# [API DOCUMENTATION](https://github.com/arkhipenko/TaskScheduler/wiki/API-Documentation)
## STATUS REQUEST:
#### CREATION:
* [StatusRequest()](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request/#statusrequest)
* [void setWaiting(unsigned int aCount = 1)](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request/#void-setwaitingunsigned-int-acount--1)
* [bool signal(int aStatus)](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request/#bool-signalint-astatus)
* [bool signalComplete (int aStatus)](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request/#bool-signalcomplete-int-astatus)
* [bool pending()](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request/#bool-pending)
* [bool completed()](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request/#bool-completed)
* [int getStatus()](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request/#int-getstatus)
* [int getCount()](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request/#int-getcount)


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