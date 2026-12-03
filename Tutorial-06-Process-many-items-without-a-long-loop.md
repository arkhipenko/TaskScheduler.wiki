# Tutorial 6: Process many items without a long loop

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

- Each 2 seconds read an analog input 1000 times and print the average.
- A heartbeat LED changes state each 50 ms. It stands for all the other jobs that must not stop.

The same shape: send 1000 bytes, clear 1000 records, draw 1000 pixels. Each item is short, but all of them together are long.

**Parts:** Arduino Uno. A signal on A0, or nothing connected.

## The usual solution: a `for` loop

Sketch: [`Tutorial06_Samples_Loop`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial06_Samples_Loop)

```cpp
// Job 2: read the input 1000 times
void sampleAll() {
  unsigned long start = millis();
  unsigned long sum = 0;
  for (unsigned int i = 0; i < SAMPLES; i++) {
    sum += analogRead(SIGNAL_PIN);
  }
  Serial.print(F("average: "));
  Serial.print(sum / SAMPLES);
  Serial.print(F("  time for all readings, ms: "));
  Serial.print(millis() - start);
  Serial.print(F("  longest LED gap, ms: "));
  Serial.println(longestGap);
}
```

`loop()` calls `sampleAll()` each 2 seconds and handles the LED with `millis()`.

## How it fails

The sketch has no `delay()`. But the `for` loop holds the processor until all 1000 readings are done. One `analogRead()` takes about 100 microseconds on an Uno (Arduino reference), so the loop takes about 100 ms.

The sketch prints the longest time between two LED changes. The LED must change each 50 ms.

**Result in the simulation:** the 1000 readings took 100 ms, and the longest time between two LED changes was 100 ms.

With 10000 items the stop is 1 second. A button read each 20 ms ([tutorial 2](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-02-Blink-an-LED-and-read-a-button)) can lose presses in that time.

## The TaskScheduler solution: the scheduler counts the loop

Sketch: [`Tutorial06_Samples_Tasks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial06_Samples_Tasks)

```cpp
// Callback prototypes
void heartbeatCallback();
void batchCallback();
void sampleCallback();
bool sampleOnEnable();
void sampleOnDisable();

Scheduler ts;

Task tHeartbeat(HEARTBEAT_MS * TASK_MILLISECOND, TASK_FOREVER, &heartbeatCallback, &ts, true);
Task tBatch    (BATCH_MS * TASK_MILLISECOND,     TASK_FOREVER, &batchCallback,     &ts, true);
// The loop: 1000 runs with no wait between them. Created disabled
Task tSample   (TASK_IMMEDIATE,                  SAMPLES,      &sampleCallback,    &ts, false, &sampleOnEnable, &sampleOnDisable);
```

```cpp
// Job 2: start the readings. Runs every 2 seconds
void batchCallback() {
  tSample.restart();
}

// Before the loop: runs one time when tSample is enabled
bool sampleOnEnable() {
  sum = 0;
  batchStart = millis();
  return true;
}

// The body of the loop: one reading for each run
void sampleCallback() {
  sum += analogRead(SIGNAL_PIN);
}

// After the loop: runs one time when the 1000 runs are done
void sampleOnDisable() {
  Serial.print(F("average: "));
  Serial.print(sum / SAMPLES);
  Serial.print(F("  time for all readings, ms: "));
  Serial.print(millis() - batchStart);
  Serial.print(F("  longest LED gap, ms: "));
  Serial.println(longestGap);
}
```

The three parts of the `for` loop become three functions of one task:

| Part of the loop | In the task |
|------------------|-------------|
| Before the loop (`sum = 0`) | OnEnable |
| The body, 1000 times | The callback, with 1000 runs |
| After the loop (print) | OnDisable |

What is new:

- **`TASK_IMMEDIATE`** is an interval of zero: the task is due on each pass of the scheduler.
- **The number of runs is the loop counter.** After 1000 runs the scheduler disables the task and calls OnDisable.
- **Between two readings the scheduler looks at the other tasks.** The heartbeat runs on time.
- **You are already in a loop.** `loop()` runs again and again. The task uses that loop, and the `for` loop is not needed.

## What to measure

**Simulation, 7 seconds:**

| Sketch | Longest time between two LED changes, ms | Time for 1000 readings, ms |
|--------|------------------------------------------|----------------------------|
| `for` loop | 100 | 100 |
| TaskScheduler | 50 | 135 |

The task version keeps the LED on time and needs more time for the same work. The 135 ms is a value from the simulation, which only estimates the time of the scheduler. Both sketches print these two values: run them on your board to get the real numbers.

**Sketch size on Arduino Uno:**

| Sketch | Flash, bytes | RAM, bytes |
|--------|--------------|------------|
| `for` loop | 2580 | 205 |
| TaskScheduler | 5148 | 369 |

## The limits

- **The work takes longer in total.** Each run has the cost of one scheduler pass. If that is too much, do a small group of items in each run: 10 readings in a run, and 100 runs. [Tutorial 11](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-11-Share-data-without-locks-on-ESP32) uses such groups.
- **Other tasks run between two items.** If all items must come from the same moment, or no other task can change the data during the work, this method is not correct for the job.
- **The readings must be done before the next start.** `tBatch` calls `restart()` each 2 seconds. If the 1000 runs are not done at that time, they start again from zero and no result is printed.
- **No idle sleep during the work.** A task with `TASK_IMMEDIATE` is always due, so the scheduler has no idle pass ([tutorial 10](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-10-Save-power-on-a-battery-device)).
- **One item must be short.** If one item takes 50 ms, cut the item, not only the loop ([tutorial 5](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-05-Read-a-slow-sensor-without-delay)).

**Next:** [Tutorial 7: Wait for three sensors with a timeout](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-07-Wait-for-three-sensors-with-a-timeout)
