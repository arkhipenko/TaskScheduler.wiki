# Tutorial 7: Wait for three sensors with a timeout

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

- Each 2 seconds start three sensors. Each sensor needs a different time for its result.
- When all three results are there, print them.
- If a sensor gives no answer in 1 second, report it and continue.
- A heartbeat LED changes state each 50 ms. It stands for all the other jobs that must not stop.

**Parts:** Arduino Uno, no other parts. The three sensors are simulated in the sketch: they are ready after 120 ms, 250 ms and 400 ms. In each third cycle sensor 2 gives no answer, so that you can see what a dead sensor does.

## The usual solution: loops that wait

Sketch: [`Tutorial07_Sensors_Polling`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial07_Sensors_Polling)

```cpp
// Job 2: start the sensors, wait for each of them, print the results
void readAll() {
  startSensors();
  for (uint8_t i = 0; i < SENSORS; i++) {
    while (!sensorReady(i)) { }        // wait for this sensor
    value[i] = sensorRead(i);
  }
  Serial.print(F("cycle "));
  Serial.print(cycle);
  Serial.print(F(": results"));
  for (uint8_t i = 0; i < SENSORS; i++) {
    Serial.print(F(" "));
    Serial.print(value[i]);
  }
  Serial.print(F("  longest LED gap, ms: "));
  Serial.println(longestGap);
}
```

`loop()` calls `readAll()` each 2 seconds and handles the LED with `millis()`.

## How it fails

It fails in two ways.

1. **The wait stops all other jobs.** The `while` loops hold the processor until the slowest sensor is ready.
2. **A dead sensor stops the sketch.** The `while` loop for that sensor never ends.

**Result in the simulation:**

| Cycle | What the sketch did |
|-------|---------------------|
| 1 and 2 | Printed the results. The longest time between two LED changes was 400 ms (it must be 50 ms). |
| 3 | Sensor 2 gave no answer. The sketch never came back: no line, no LED change. |

You can add a time limit to each `while` loop. That removes the second problem and not the first one: with three dead sensors and a limit of 1 second each, the sketch stops for 3 seconds in each cycle.

## The TaskScheduler solution: a status request with a timeout

Sketch: [`Tutorial07_Sensors_Tasks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial07_Sensors_Tasks)

Two compile options turn on the parts of the library that this sketch uses. They must come before the `#include` line:

```cpp
#define _TASK_STATUS_REQUEST           // StatusRequest objects
#define _TASK_TIMEOUT                  // timeout for tasks and status requests
#include <TaskScheduler.h>
```

```cpp
// Callback prototypes
void heartbeatCallback();
void cycleCallback();
void pollCallback();
void resultCallback();

Scheduler     ts;
StatusRequest allReady;                // counts the results of the three sensors

Task tHeartbeat(HEARTBEAT_MS * TASK_MILLISECOND, TASK_FOREVER, &heartbeatCallback, &ts, true);
Task tCycle    (CYCLE_MS * TASK_MILLISECOND,     TASK_FOREVER, &cycleCallback,     &ts, true);
Task tPoll     (POLL_MS * TASK_MILLISECOND,      TASK_FOREVER, &pollCallback,      &ts, false);
Task tResult   (&resultCallback, &ts);           // has no interval: it waits for a status request
```

```cpp
// Job 2, step 1: start the sensors and return. Runs every 2 seconds
void cycleCallback() {
  startSensors();
  for (uint8_t i = 0; i < SENSORS; i++) done[i] = false;
  allReady.setWaiting(SENSORS);        // three results must come. The timeout starts here
  tResult.waitFor(&allReady);          // run tResult when the status request is complete
  tPoll.enable();
}

// Job 2, step 2: look at the sensors. Runs every 10 ms while results are missing
void pollCallback() {
  for (uint8_t i = 0; i < SENSORS; i++) {
    if (!done[i] && sensorReady(i)) {
      value[i] = sensorRead(i);
      done[i] = true;
      allReady.signal();               // one result came
    }
  }
}

// Job 2, step 3: print. Runs one time: after the third result, or after the timeout
void resultCallback() {
  tPoll.disable();
  Serial.print(F("cycle "));
  Serial.print(cycle);
  if (allReady.getStatus() == TASK_SR_TIMEOUT) {
    Serial.print(F(": timeout, no answer from sensor"));
    for (uint8_t i = 0; i < SENSORS; i++) {
      if (!done[i]) {
        Serial.print(F(" "));
        Serial.print(i + 1);
      }
    }
  }
  else {
    Serial.print(F(": results"));
    for (uint8_t i = 0; i < SENSORS; i++) {
      Serial.print(F(" "));
      Serial.print(value[i]);
    }
  }
  Serial.print(F("  longest LED gap, ms: "));
  Serial.println(longestGap);
}

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  allReady.setTimeout(TIMEOUT_MS * TASK_MILLISECOND);
  lastChange = millis();
  ts.startNow();                       // task timing starts here, at the end of setup()
}
```

What is new:

- **A `StatusRequest`** is an object that tasks can wait for. `setWaiting(3)` means: three signals must come. Each `signal()` counts one down. At zero the request is complete.
- **`tResult.waitFor(&allReady)`** enables `tResult`, but the scheduler does not call it while the request is not complete. It then runs one time.
- **`tPoll`** looks at the sensors each 10 ms and returns. It signals each result one time.
- **The timeout belongs to the request**, not to a loop. `setTimeout()` sets the limit, and the time starts at `setWaiting()`. After the limit the scheduler completes the request with the status `TASK_SR_TIMEOUT`, and `tResult` runs and reports.
- **Nothing waits.** The heartbeat and all other tasks run during the 400 ms and during the timeout.

## What to measure

**Simulation, 13 seconds:**

| Sketch | Cycles 1 and 2 | Cycle 3 (sensor 2 gives no answer) | Longest time between two LED changes |
|--------|----------------|------------------------------------|--------------------------------------|
| Loops that wait | results printed | never came back | 400 ms, then the LED stopped |
| TaskScheduler | results printed | `timeout, no answer from sensor 2`, 1 second after the start of the cycle | 50 ms in all cycles |

After the timeout the task version continued: cycles 4 and 5 printed results, and cycle 6 had the next timeout.

Both sketches print the longest time between two LED changes. Run them on your board and compare.

**Sketch size on Arduino Uno:**

| Sketch | Flash, bytes | RAM, bytes |
|--------|--------------|------------|
| Loops that wait | 2764 | 229 |
| TaskScheduler | 6602 | 527 |

The two options make each task larger. This sketch has four tasks and one status request.

## The limits

- **`waitFor()` is for one event.** `tResult` runs one time. Call `setWaiting()` and `waitFor()` again for the next cycle, as `cycleCallback()` does.
- **Call `setWaiting()` before `waitFor()`.** A task that waits for a request that is already complete runs at once.
- **A result is seen up to 10 ms late**, because `tPoll` looks each 10 ms. If a sensor gives an interrupt, set a flag in the handler and signal from a task ([tutorial 8](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt)).
- **A negative status completes the request at once.** `signal(-1)` from one sensor ends the wait for all of them. Use it to report an error.
- **The same options in all files.** If your sketch has more than one source file that includes the library, each file must see the same `#define` lines. See [Compile options](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options).
- **The simulated sensors are not real sensors.** A real sensor library must give you a start function and a ready test. See [tutorial 5](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-05-Read-a-slow-sensor-without-delay).

More on status requests: [StatusRequest API](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request). The library example `Scheduler_example05_StatusRequest` does a similar job with one task for each sensor.

**Next:** [Tutorial 8: React to an interrupt](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt)
