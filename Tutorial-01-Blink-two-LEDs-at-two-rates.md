# Tutorial 1: Blink two LEDs at two rates

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

- LED A changes state each 500 ms.
- LED B changes state each 300 ms.

This is the smallest job that needs two things done "at the same time".

**Parts:** Arduino Uno. LED A is the on-board LED. LED B with a resistor from pin 12 to GND. The sketches also run with no LED B: they print the time between two changes of each LED.

## The usual solution: `delay()`

Sketch: [`Tutorial01_TwoLeds_Delay`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial01_TwoLeds_Delay)

```cpp
void loop() {
  changeA();
  delay(LED_A_MS);
  changeB();
  delay(LED_B_MS);
}
```

## How it fails

The two `delay()` calls add up. One pass of `loop()` takes 500 ms + 300 ms, and each LED changes one time in each pass.

**Result in the simulation:**

| LED | Must change each | Changes each |
|-----|------------------|--------------|
| A | 500 ms | 800 ms |
| B | 300 ms | 800 ms |

A different order of the two `delay()` calls does not correct this. While `delay()` waits for one LED, the sketch cannot change the other one.

## The TaskScheduler solution: two tasks

Sketch: [`Tutorial01_TwoLeds_Tasks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial01_TwoLeds_Tasks)

```cpp
// Callback prototypes
void changeA();
void changeB();

Scheduler ts;

// One task for each LED: interval, number of runs, callback, scheduler, enabled
Task tLedA(LED_A_MS * TASK_MILLISECOND, TASK_FOREVER, &changeA, &ts, true);
Task tLedB(LED_B_MS * TASK_MILLISECOND, TASK_FOREVER, &changeB, &ts, true);
```

```cpp
void setup() {
  Serial.begin(115200);
  pinMode(LED_A_PIN, OUTPUT);
  pinMode(LED_B_PIN, OUTPUT);
  lastA = lastB = millis();
  ts.startNow();                       // task timing starts here, at the end of setup()
}

void loop() {
  ts.execute();
}
```

The functions `changeA()` and `changeB()` are the same as in the first sketch. Only the way they are called is different.

What is new:

- **`Scheduler ts`** is the object that calls the tasks.
- **`Task`** connects a function (the callback) with an interval and a number of runs. `TASK_FOREVER` means no limit. The last two parameters put the task into the scheduler and enable it.
- **`ts.execute()`** is the only line in `loop()`. On each pass the scheduler looks at each task and calls the callbacks that are due.
- **`ts.startNow()`** at the end of `setup()` tells the scheduler that the time of all tasks starts now. Without it, a long `setup()` makes the tasks run several times at the start, to catch up. See [`startNow()`](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler#void-startnow-bool-arecursive--true).

## What to measure

**Time between two changes of each LED** (simulation):

| Sketch | LED A | LED B |
|--------|-------|-------|
| `delay()` | 800 ms | 800 ms |
| TaskScheduler | 500 ms | 300 ms |

Both sketches print these times. Run them on your board and compare.

**Add a third LED** that changes each 700 ms. In the task sketch this is one more `Task` line and one more callback. In the `delay()` sketch you must write the timing again from the start, for example with one short `delay()` and a counter for each LED.

**Sketch size on Arduino Uno:**

| Sketch | Flash, bytes | RAM, bytes |
|--------|--------------|------------|
| `delay()` | 2560 | 198 |
| TaskScheduler | 4650 | 323 |

The library costs about 2100 bytes of flash and about 125 bytes of RAM in this sketch.

## The limits

- **You can do this job with `millis()` and no library.** [Tutorial 2](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-02-Blink-an-LED-and-read-a-button) shows that solution and compares it with tasks.
- **A callback must return quickly.** The scheduler calls one callback at a time. While `changeA()` runs, `changeB()` waits. Here each callback takes much less than 1 ms, so the wait is not visible.
- **The time is not exact.** A task runs when it is due or a little later. The period does not drift: the scheduler plans the next run from the planned time of this run, not from the time it really started.
- **Printing takes time.** These sketches print in the callbacks to show the numbers. Remove the print lines when you do not need them.

**Next:** [Tutorial 2: Blink an LED and read a button](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-02-Blink-an-LED-and-read-a-button)
