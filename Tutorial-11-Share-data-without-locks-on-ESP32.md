# Tutorial 11: Share data without locks on ESP32

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

- Two jobs add 1 to the same counter, 200000 times each.
- The correct result is 400000.

The counter stands for all data and devices that two jobs share: a total, a buffer, a display, an I2C bus.

**Parts:** an ESP32 board with two cores (for example an ESP32 DevKit). No wiring.

## The usual solution on ESP32: one FreeRTOS task for each job

Sketch: [`Tutorial11_Shared_FreeRTOS`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial11_Shared_FreeRTOS)

```cpp
volatile unsigned long counter = 0;    // shared by the two tasks
volatile bool doneA = false;           // each flag is written by one task only
volatile bool doneB = false;
SemaphoreHandle_t counterMutex;

// The same function runs as two tasks
void countTask(void* param) {
  volatile bool* done = (volatile bool*) param;

  for (unsigned long i = 0; i < COUNT_TO; i++) {
#if USE_MUTEX
    xSemaphoreTake(counterMutex, portMAX_DELAY);
    counter = counter + 1;
    xSemaphoreGive(counterMutex);
#else
    counter = counter + 1;             // read, add, write: the other task can run in between
#endif
    if (i % 10000 == 0) vTaskDelay(1); // let the idle task run
  }

  *done = true;
  vTaskDelete(NULL);
}

// Start one round: two tasks, one on each core
void startRound() {
  counter = 0;
  doneA = false;
  doneB = false;
  xTaskCreatePinnedToCore(countTask, "countA", 4096, (void*) &doneA, 1, NULL, 0);
  xTaskCreatePinnedToCore(countTask, "countB", 4096, (void*) &doneB, 1, NULL, 1);
}
```

## How it fails

`counter = counter + 1` is three steps: read, add, write. The two tasks run at the same time on two cores. When the two tasks read the same value, they write the same result, and one addition is lost.

**Test:** build the sketch with `USE_MUTEX 0` and read the serial monitor. Each round prints the expected and the counted value.

**Expected result:** a counted value below 400000 that changes from round to round. This result is not from a measurement: we built this sketch but did not run it on a board.

## The usual fix: a mutex

Build the same sketch with `USE_MUTEX 1`. A mutex lets only one task at a time change the counter, so the result is 400000.

The cost:

- **Each access needs the mutex.** One place in the code without it brings the fault back. The compiler gives no warning.
- **Each addition now has two calls to the RTOS.** The count takes longer.
- **Two mutexes can block each other.** Task A holds mutex 1 and waits for mutex 2. Task B holds mutex 2 and waits for mutex 1. The two tasks wait and do not continue (a deadlock).
- **Each FreeRTOS task needs its own stack.** This sketch gives 4096 bytes to each task. You must find the correct size for each task.

## The TaskScheduler solution: the same jobs in one thread

Sketch: [`Tutorial11_Shared_Tasks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial11_Shared_Tasks)

```cpp
// Shared by the two tasks. volatile is not necessary here: it is kept
// so that the addition is the same code as in sketch 1
volatile unsigned long counter = 0;

// Callback prototypes
void countCallback();
void reportCallback();

Scheduler ts;

// Both counting tasks use the same callback
Task tCountA(TASK_IMMEDIATE, COUNT_TO / BATCH, &countCallback, &ts, true);
Task tCountB(TASK_IMMEDIATE, COUNT_TO / BATCH, &countCallback, &ts, true);
Task tReport(100 * TASK_MILLISECOND, TASK_FOREVER, &reportCallback, &ts, true);

// One run: add 1000 and return, so that the other tasks can run
void countCallback() {
  for (unsigned long i = 0; i < BATCH; i++) {
    counter = counter + 1;
  }
}

// When both counting tasks are complete: print the result and start again
void reportCallback() {
  if (tCountA.isEnabled() || tCountB.isEnabled()) return;

  Serial.print(F("expected: "));
  Serial.print(2 * COUNT_TO);
  Serial.print(F("  counted: "));
  Serial.println(counter);

  counter = 0;
  tCountA.restartDelayed(2 * TASK_SECOND);
  tCountB.restartDelayed(2 * TASK_SECOND);
}
```

What is new:

- **The two counting tasks run in one thread**, the thread that runs `loop()`. The scheduler calls one callback at a time, and a callback runs to its end.
- **No callback can run in the middle of the three steps** of a different callback. The counter needs no mutex.
- **The work is cut in parts.** One run of `countCallback()` adds 1000 and returns. Then the scheduler can run the other tasks.

## What to measure

Compare the counted value with 400000 in each sketch.

| Sketch | Counted | Source |
|--------|---------|--------|
| FreeRTOS tasks, `USE_MUTEX 0` | below 400000 | expected, not measured |
| FreeRTOS tasks, `USE_MUTEX 1` | 400000 | expected, not measured |
| TaskScheduler | 400000 | simulation on a PC, 4 rounds |

The two sketches build for ESP32 (Arduino core 3.3.9), the first one with the two `USE_MUTEX` settings. Run them on your board and compare.

## The limits

- **One core only.** All TaskScheduler tasks of one scheduler run in one thread. The FreeRTOS sketch uses two cores; the TaskScheduler sketch does not. If the work needs two cores, use RTOS tasks for that work.
- **No task can stop another task.** If one job must stop another job to keep a deadline, it needs an RTOS task or an interrupt.
- **Other threads still run.** On ESP32, interrupt handlers and other RTOS tasks can run at any time. Data that you share with them needs the same protection as before.
- **Calls from other threads go through a queue.** To control a Task from a different RTOS task, see [Using `_TASK_THREAD_SAFE`](https://github.com/arkhipenko/TaskScheduler/wiki/Using-_TASK_THREAD_SAFE-Compile-Option).

You can use the two together: RTOS tasks for the work that must run in parallel, and TaskScheduler tasks in one thread for the application logic.

**Next:** [Tutorial 12: A complete irrigation controller](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-12-A-complete-irrigation-controller)
