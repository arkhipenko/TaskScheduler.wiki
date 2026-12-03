# Tutorial 9: Find the slow task

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

A sketch has three tasks:

- `blink` changes an LED each 10 ms,
- `measure` reads an input each 100 ms,
- `display` updates a display each 600 ms.

The LED does not look regular. One callback is too slow and makes the other tasks late. Find which one, with numbers.

This tutorial has one sketch. It shows a tool, not a second way to do a job.

**Parts:** Arduino Uno, no other parts. The display is simulated: the function `drawPart()` waits 5 ms and stands for a slow library call.

## The usual solution: a guess

Without numbers you read the code and guess, or you put `Serial.println(millis())` in some places and compare the lines. This takes time, and the print lines change the timing that you want to see.

## The TaskScheduler solution: ask the scheduler

Sketch: [`Tutorial09_SlowTask`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial09_SlowTask)

The scheduler knows when each run was planned and when it started. The compile option `_TASK_TIMECRITICAL` keeps these two values for each task:

| Function | What it gives |
|----------|---------------|
| `getStartDelay()` | How late this run started: the time from the planned start to the real start. |
| `getOverrun()` | The time from this start to the next planned start. A negative value means the next run was already due when this run started: the task is behind its schedule. |

The sketch collects three things for each task: the longest start delay, the number of runs behind schedule, and the longest time one callback ran.

```cpp
// ---- Data for the report: one set for each task ----
const uint8_t TASKS = 3;
const char* const NAME[TASKS] = { "blink", "measure", "display" };

long          worstDelay[TASKS];       // longest start delay, ms
unsigned int  lateRuns[TASKS];         // runs that started after the next run was due
unsigned long longestRun[TASKS];       // longest callback time, microseconds
unsigned long busyTime[TASKS];         // sum of the callback times, microseconds

// Call at the start of a callback
unsigned long noteStart(uint8_t i) {
  Task& t = ts.currentTask();
  if (t.getStartDelay() > worstDelay[i]) worstDelay[i] = t.getStartDelay();
  if (t.getOverrun() < 0) lateRuns[i]++;
  return micros();
}

// Call at the end of a callback
void noteEnd(uint8_t i, unsigned long startMicros) {
  unsigned long us = micros() - startMicros;
  if (us > longestRun[i]) longestRun[i] = us;
  busyTime[i] += us;
}
```

Each callback calls `noteStart()` as its first line and `noteEnd()` as its last line:

```cpp
// Task 3: the display
void displayCallback() {
  unsigned long t0 = noteStart(2);
#if SPLIT_DISPLAY
  drawPart();                          // one part for each run, every 100 ms
#else
  for (uint8_t i = 0; i < DISPLAY_PARTS; i++) drawPart();   // all parts in one run, every 600 ms
#endif
  noteEnd(2, t0);
}
```

A report task prints one short line each second, for one task at a time. A long report would hold the other tasks and change the result.

## What to measure

**Report lines in the simulation**, with `SPLIT_DISPLAY 0`:

```
blink: delay 30 ms, late 7, run 10 us, share 0 %
measure: delay 30 ms, late 0, run 110 us, share 0 %
display: delay 0 ms, late 0, run 30010 us, share 5 %
```

How to read the lines:

- **`delay`** shows the tasks that had to wait. `blink` and `measure` started up to 30 ms late.
- **`late`** shows the tasks that fell behind schedule. `blink` must run each 10 ms, so a wait of 30 ms puts it behind. `measure` has 100 ms between runs, so the same wait does no harm to it.
- **`run`** shows the cause. One run of `display` takes 30 ms. During that time no other task can start.
- **`share`** is the part of the time the processor was in the callbacks of this task. `display` is slow, but it uses only 5 percent of the time. The problem is the length of one run, not the load.

The `run` values of `blink` and `measure` come from the simulation, which counts only the calls of the clock. On a board they are larger.

**The correction.** `display` does its work in six parts of 5 ms. With `SPLIT_DISPLAY 1` the task runs six times more frequently and does one part in each run:

```
blink: delay 5 ms, late 0, run 10 us, share 0 %
measure: delay 5 ms, late 0, run 110 us, share 0 %
display: delay 0 ms, late 0, run 5010 us, share 5 %
```

| Value | One long run | Six short runs |
|-------|--------------|----------------|
| Longest start delay of `blink` | 30 ms | 5 ms |
| Runs of `blink` behind schedule, in 3 seconds | 6 to 8 | 0 |
| Longest run of `display` | 30 ms | 5 ms |
| Time in `display` callbacks | 5 % | 5 % |

The work is the same. Only the length of one run changed. [Tutorial 5](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-05-Read-a-slow-sensor-without-delay) and [tutorial 6](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-06-Process-many-items-without-a-long-loop) show two ways to cut a long callback.

**Sketch size on Arduino Uno:** 5974 bytes of flash, 561 bytes of RAM.

## The limits

- **The start delay shows the task that waits, not the task that is slow.** You need the run time of the callbacks to find the cause. The library does not measure it: the sketch does it with `micros()`.
- **The measurement has a cost.** `_TASK_TIMECRITICAL` makes each task larger and adds work to each scheduler pass. Remove the option and the report from the final sketch if you do not need them.
- **A task that is behind schedule runs again at once** until it is on schedule again. That is the default. Other rules are available with the option `_TASK_SCHEDULING_OPTIONS`: see [Compile options](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options).
- **A callback that never returns gives no report.** For that case use a watchdog timer with task IDs and control points (option `_TASK_WDT_IDS`, example `Scheduler_example07_WDT`).
- **The library also has numbers for the scheduler as a whole:** `getCpuLoadTotal()`, `getCpuLoadCycle()` and `getCpuLoadIdle()`. See the [Scheduler API](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler) and the example `Scheduler_example24_CPU_LOAD`.

**Next:** [Tutorial 10: Save power on a battery device](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-10-Save-power-on-a-battery-device)
