# Tutorial 12: A complete irrigation controller

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

A controller that waters one plant:

- Read a soil probe each 10 seconds. The probe gets power only for the reading and needs 100 ms to settle.
- If the soil is dry, run the pump for 5 seconds. Then let the water soak in for 20 seconds before a new watering can start.
- A press of the button starts a watering at once. A press during a watering stops it.
- The pump must be off after a watering ends, however it ends.
- A heartbeat LED changes state each 500 ms.
- On an ESP32, a second thread also asks for a watering each 60 seconds. It stands for a network thread that receives a remote command.

This tutorial has no "usual solution". It puts the methods of tutorials 1 to 11 into one sketch.

**Parts:** Arduino Uno or ESP32, a soil probe, a pump with a driver (a relay or a transistor), one push button. The pins are constants at the top of the sketch. The sketch also runs with nothing connected: it prints each event with its time.

Sketch: [`Tutorial12_Irrigation`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial12_Irrigation). It has three files:

| File | What it holds |
|------|---------------|
| `Tutorial12_Irrigation.ino` | The tasks |
| `TsOptions.h` | The compile options of the library |
| `RequestQueue.cpp` | The request queue for the second thread (ESP32 only) |

## The design: one task for each job

```cpp
Scheduler ts;

Task tHeartbeat (HEARTBEAT_MS * TASK_MILLISECOND,    TASK_FOREVER, &heartbeatCallback,  &ts, true);
Task tProbeStart(PROBE_PERIOD_MS * TASK_MILLISECOND, TASK_FOREVER, &probeStartCallback, &ts, true);
Task tProbeRead (TASK_IMMEDIATE,                     TASK_ONCE,    &probeReadCallback,  &ts, false);
// One watering: pump on, soak, done. OnDisable turns the pump off
Task tWater     (TASK_IMMEDIATE,                     TASK_FOREVER, &pumpOnCallback,     &ts, false, NULL, &waterOnDisable);
Task tButton    (BUTTON_POLL_MS * TASK_MILLISECOND,  TASK_FOREVER, &buttonCallback,     &ts, true);
Task tSummary   (&summaryCallback, &ts);             // waits for the end of a watering
#if defined(ARDUINO_ARCH_ESP32)
Task tRemote    (TASK_IMMEDIATE,                     TASK_ONCE,    &remoteCallback,     &ts, false);
#endif
```

| Task | Runs | What it does | Method from |
|------|------|--------------|-------------|
| `tHeartbeat` | each 500 ms | changes the LED | [tutorial 1](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-01-Blink-two-LEDs-at-two-rates) |
| `tProbeStart` | each 10 s | turns the probe on, starts `tProbeRead` | [tutorial 5](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-05-Read-a-slow-sensor-without-delay) |
| `tProbeRead` | one time, 100 ms later | reads the probe, starts a watering if the soil is dry | [tutorial 5](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-05-Read-a-slow-sensor-without-delay) |
| `tWater` | when started | pump on, soak, done. OnDisable turns the pump off | [tutorial 3](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-03-Beep-three-times-and-always-end-silent), [tutorial 4](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-04-Run-a-traffic-light-as-a-state-machine) |
| `tButton` | each 20 ms | reads the flag that the interrupt handler sets | [tutorial 8](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt) |
| `tSummary` | after each watering | prints one line | [tutorial 7](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-07-Wait-for-three-sensors-with-a-timeout) |
| `tRemote` | on a request from the second thread | starts a watering | [tutorial 11](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-11-Share-data-without-locks-on-ESP32) |

## The watering: a state machine with a safe end

```cpp
// Start one watering, if none is in progress. Call only from a task callback
void startWatering() {
  if (tWater.isEnabled()) return;
  tWater.setCallback(&pumpOnCallback);
  tWater.restart();
  tSummary.waitFor(tWater.getInternalStatusRequest());   // run tSummary when tWater ends
}
```

```cpp
// Watering, state 1: pump on for 5 seconds
void pumpOnCallback() {
  digitalWrite(PUMP_PIN, HIGH);
  Serial.print(millis());
  Serial.println(F(" ms: pump on"));
  tWater.setCallback(&soakCallback);
  tWater.delay(PUMP_MS * TASK_MILLISECOND);
}

// Watering, state 2: pump off, let the water soak in for 20 seconds
void soakCallback() {
  digitalWrite(PUMP_PIN, LOW);
  Serial.print(millis());
  Serial.println(F(" ms: pump off, soak"));
  tWater.setCallback(&waterDoneCallback);
  tWater.delay(SOAK_MS * TASK_MILLISECOND);
}

// Watering, state 3: done
void waterDoneCallback() {
  tWater.disable();
}

// Runs each time tWater is disabled, from any state
void waterOnDisable() {
  digitalWrite(PUMP_PIN, LOW);
}
```

- **Three states, three callbacks**, as the traffic light of tutorial 4. `tWater.delay()` gives the time in each state and does not wait.
- **One place turns the pump off for all ends:** `waterOnDisable()`. It runs when the watering is done and also when the button stops it, as the buzzer of tutorial 3.
- **`startWatering()` has three callers:** the probe, the button and the remote command. All three run as task callbacks in one thread, so the test `tWater.isEnabled()` and the start cannot be cut by another caller. No lock is needed.
- **`tSummary` waits for the end of `tWater`.** Each task has a status request of its own that completes when the task is disabled. `getInternalStatusRequest()` gives it, and `waitFor()` waits for it, as in tutorial 7.

## The button: the handler sets a flag

```cpp
// The interrupt handler only sets a flag
void buttonHandler() {
  buttonFlag = true;
}

// The button. Runs every 20 ms and reads the flag
void buttonCallback() {
  if (!buttonFlag) return;
  buttonFlag = false;
  if (millis() - lastPress < BUTTON_LOCK_MS) return;   // contact bounce
  lastPress = millis();
  Serial.print(millis());
  Serial.println(F(" ms: button"));
  if (tWater.isEnabled()) tWater.disable();            // stop: OnDisable turns the pump off
  else                    startWatering();
}
```

The handler does not call a Task method. `tButton` reads the flag each 20 ms, as in tutorial 8. The 300 ms lock time removes the contact bounce of the button: without it, one press can start a watering and stop it again.

## The options: one header for all files

```cpp
#ifndef TS_OPTIONS_H
#define TS_OPTIONS_H

#define _TASK_STATUS_REQUEST           // a task can wait for the end of another task

#if defined(ARDUINO_ARCH_AVR)
#define _TASK_SLEEP_ON_IDLE_RUN        // idle sleep after a pass with no work
#endif

#if defined(ARDUINO_ARCH_ESP32)
#define _TASK_THREAD_SAFE              // requests from other threads go through a queue
#endif

#endif
```

The idle sleep of tutorial 10 costs one line on an AVR board. The sketch has more than one source file, so the options are in a header that each file includes first. Each file that includes the library must see the same options.

## The second thread on ESP32: a request, not a call

```cpp
// Runs in the scheduler thread when the second thread asked for a watering
void remoteCallback() {
  Serial.print(millis());
  Serial.println(F(" ms: remote command"));
  startWatering();
}

// The second thread. It must not call Task methods. It sends a request to the scheduler
void remoteThread(void* parameter) {
  (void) parameter;
  for (;;) {
    vTaskDelay(pdMS_TO_TICKS(REMOTE_MS));
    ts.requestAction(&tRemote, TASK_REQUEST_RESTART, 0, 0, 0, 0, 0);
  }
}
```

The second thread must not call `startWatering()` or a Task method: it could cut into a callback of the scheduler thread, and then the data of the tasks are not safe (tutorial 11 explains the problem with a counter). It calls `requestAction()`. The request goes into a queue. The scheduler takes it out in its own thread and restarts `tRemote`, and `remoteCallback()` then runs as a normal callback.

The library needs two queue functions from you. They are in `RequestQueue.cpp`:

```cpp
static QueueHandle_t tsQueue = NULL;

// Call one time in setup(), before another thread sends a request
void initRequestQueue() {
  tsQueue = xQueueCreate(TS_QUEUE_LEN, sizeof(_task_request_t));
}

// Called by requestAction(), in the thread or interrupt handler that sends the request
bool _task_enqueue_request(_task_request_t* req) {
  if (tsQueue == NULL) return false;
  if (xPortInIsrContext()) {
    BaseType_t woken = pdFALSE;
    BaseType_t rc = xQueueSendFromISR(tsQueue, req, &woken);
    if (woken) portYIELD_FROM_ISR();
    return (rc == pdTRUE);
  }
  return (xQueueSend(tsQueue, req, pdMS_TO_TICKS(TS_ENQUEUE_WAIT_MS)) == pdTRUE);
}

// Called by the scheduler in execute(). It must not wait
bool _task_dequeue_request(_task_request_t* req) {
  if (tsQueue == NULL) return false;
  return (xQueueReceive(tsQueue, req, 0) == pdTRUE);
}
```

These two functions must be in a source file of their own. If you put them into the sketch file that includes `TaskScheduler.h`, the build stops with a "redefinition" error. More: [Using `_TASK_THREAD_SAFE`](https://github.com/arkhipenko/TaskScheduler/wiki/Using-_TASK_THREAD_SAFE-Compile-Option).

## What to measure

**The Uno version in the simulation**, 100 seconds. The soil reading was 600 (wet), then 300 (dry) from second 15 to second 26. The button was pressed at second 60 and at second 62.

```
   100 ms: soil 600
 10100 ms: soil 600
 20100 ms: soil 300
 20100 ms: pump on
 25100 ms: pump off, soak
 30100 ms: soil 600
 40100 ms: soil 600
 45100 ms: watering 1 ended
 50100 ms: soil 600
 60000 ms: button
 60000 ms: pump on
 60100 ms: soil 600
 62000 ms: button
 62000 ms: watering 2 ended
```

- The dry reading started the pump in the same millisecond. The pump ran 5 seconds, and the watering ended 20 seconds later.
- The second press stopped the watering after 2 seconds. The pump pin went LOW at that moment, through `waterOnDisable()`.
- The probe readings came each 10 seconds during the waterings.

**The ESP32 version** was built, with the second thread and the request queue. We did not run it on a board.

**Sketch size:**

| Board | Flash, bytes | RAM, bytes |
|-------|--------------|------------|
| Arduino Uno | 6914 | 524 |
| ESP32 | 309040 | 23252 |

## The limits

- **This is a teaching sketch, not a product.** It does not keep settings after a reset, it does not find a broken probe or an empty tank, and it prints in the callbacks.
- **A long callback makes the pump late.** All times are "when due or a little later". Keep each callback short and measure with the method of [tutorial 9](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-09-Find-the-slow-task).
- **The request queue can be full.** `requestAction()` then returns `false`. This sketch does not test the result. Your code must.
- **A request is not immediate.** The scheduler takes requests out of the queue at the start of a pass and before each task. A request waits while a callback runs.
- **The dry limit depends on the probe.** Some probes give a lower value for dry soil, some a higher value. Set `DRY_LIMIT` and the comparison for your probe.

## Where to go from here

- **Is a cooperative scheduler the right tool for your project?** See [TaskScheduler or an RTOS?](https://github.com/arkhipenko/TaskScheduler/wiki/TaskScheduler-or-an-RTOS).
- **Rules for callbacks:** [Writing cooperative callbacks](https://github.com/arkhipenko/TaskScheduler/wiki/Writing-cooperative-callbacks).
- **When a sketch does not do what you expect:** [Common mistakes](https://github.com/arkhipenko/TaskScheduler/wiki/Common-mistakes).
- **All methods:** [API documentation](https://github.com/arkhipenko/TaskScheduler/wiki/API-Documentation).

This is the last tutorial of the series.
