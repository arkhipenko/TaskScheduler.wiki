# Tutorial 5: Read a slow sensor without `delay()`

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

- Read a soil moisture probe each 2 seconds.
- The probe gets power from a pin only for the reading. After power-on it needs time to settle. This tutorial uses 100 ms; your sensor can need a different time.
- A heartbeat LED changes state each 50 ms. It stands for all the other jobs that must not stop.

Many sensors work in this way: start, wait, read.

**Parts:** Arduino Uno. Probe power to pin 7, probe output to A0. The sketches also run with nothing connected.

## The usual solution: a function that waits

Sketch: [`Tutorial05_Sensor_Blocking`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial05_Sensor_Blocking)

```cpp
// A typical sensor function: the delay() is inside, the caller does not see it
int readProbe() {
  digitalWrite(PROBE_POWER_PIN, HIGH);
  delay(PROBE_SETTLE_MS);              // all other jobs stop for 100 ms
  int value = analogRead(PROBE_PIN);
  digitalWrite(PROBE_POWER_PIN, LOW);
  return value;
}
```

```cpp
void loop() {
  unsigned long now = millis();

  // Job 1: heartbeat LED
  if (now - lastHeartbeat >= HEARTBEAT_MS) {
    lastHeartbeat = now;
    ledOn = !ledOn;
    digitalWrite(LED_PIN, ledOn ? HIGH : LOW);
    if (now - lastChange > longestGap) longestGap = now - lastChange;
    lastChange = now;
  }

  // Job 2: probe
  if (now - lastProbe >= PROBE_PERIOD_MS) {
    lastProbe = now;
    int value = readProbe();
    Serial.print(F("probe: "));
    Serial.print(value);
    Serial.print(F("  longest LED gap, ms: "));
    Serial.println(longestGap);
  }
}
```

## How it fails

`loop()` is written correctly with `millis()`. The problem is inside `readProbe()`: it holds the processor for 100 ms. During that time no other job runs.

The sketch prints the longest time between two LED changes. The LED must change each 50 ms.

**Result in the simulation:** the longest time was 100 ms. Each probe reading makes one heartbeat period two times longer.

It becomes worse with more sensors. Three such readings one after the other stop all other jobs for 300 ms. A button read each 20 ms ([tutorial 2](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-02-Blink-an-LED-and-read-a-button)) can lose presses in that time.

Frequently the `delay()` is not in your code. It is in a library, and you see only one function call.

## The TaskScheduler solution: request, wait, read

Sketch: [`Tutorial05_Sensor_Tasks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial05_Sensor_Tasks)

The reading is cut in two steps. Each step is a task.

```cpp
// Callback prototypes
void heartbeatCallback();
void probeStartCallback();
void probeReadCallback();

Scheduler ts;

Task tHeartbeat (HEARTBEAT_MS * TASK_MILLISECOND,    TASK_FOREVER, &heartbeatCallback,  &ts, true);
Task tProbeStart(PROBE_PERIOD_MS * TASK_MILLISECOND, TASK_FOREVER, &probeStartCallback, &ts, true);
Task tProbeRead (TASK_IMMEDIATE,                     TASK_ONCE,    &probeReadCallback,  &ts, false);
```

```cpp
// Job 2, step 1: turn the probe on and return. Runs every 2 seconds
void probeStartCallback() {
  digitalWrite(PROBE_POWER_PIN, HIGH);
  tProbeRead.restartDelayed(PROBE_SETTLE_MS * TASK_MILLISECOND);
}

// Job 2, step 2: read the probe. Runs once, 100 ms after step 1
void probeReadCallback() {
  int value = analogRead(PROBE_PIN);
  digitalWrite(PROBE_POWER_PIN, LOW);
  Serial.print(F("probe: "));
  Serial.print(value);
  Serial.print(F("  longest LED gap, ms: "));
  Serial.println(longestGap);
}
```

What is new:

- **`tProbeStart`** runs each 2 seconds. It turns the probe on, asks the scheduler to run `tProbeRead` after 100 ms, and returns.
- **`tProbeRead`** is created disabled, with one run (`TASK_ONCE`). `restartDelayed()` enables it again each time.
- **The wait is in the scheduler, not in a callback.** During the 100 ms the scheduler runs the heartbeat and all other tasks.

## What to measure

**Longest time between two LED changes** (simulation, 10 seconds, the LED must change each 50 ms):

| Sketch | Longest time, ms |
|--------|------------------|
| Function that waits | 100 |
| TaskScheduler | 50 |

Both sketches print this value with each reading. Run them on your board and compare.

**Sketch size on Arduino Uno:**

| Sketch | Flash, bytes | RAM, bytes |
|--------|--------------|------------|
| Function that waits | 2642 | 205 |
| TaskScheduler | 4932 | 361 |

## The limits

- **The sensor must let you divide the reading.** If a library gives you only one call that waits, you cannot cut it in two. Look for a start function and a read function, or a setting that turns the wait off. See also [Creating TaskScheduler friendly libraries](https://github.com/arkhipenko/TaskScheduler/wiki/Creating-TaskScheduler---friendly-libraries).
- **The read comes after 100 ms or a little later.** If a different callback runs when the time comes, the read waits until that callback returns. This is correct for a settle time. It is not sufficient where the time must be accurate.
- **Short waits stay.** `analogRead()` takes about 100 microseconds on an Uno (Arduino reference). That is short enough for most sketches.

**Next:** [Tutorial 6: Process many items without a long loop](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-06-Process-many-items-without-a-long-loop)
