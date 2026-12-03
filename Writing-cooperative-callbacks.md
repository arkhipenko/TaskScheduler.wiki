# Writing cooperative callbacks

TaskScheduler does not stop a callback to run a different one. A callback runs until it returns. This gives you a simple and stable program: while your callback runs, no other task can change your data. It also gives you one duty: **each callback must return quickly.**

This page has the rules on one page. The [tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials) show each rule in a complete sketch.

## The three rules

1. A callback does a small piece of work and returns.
2. A callback does not wait. No `delay()`, no loop that waits for an event.
3. If a job must wait, the callback tells the scheduler when to call it again.

How quickly is "quickly"? A callback is too long when it makes a different task late by more than that task can accept. [Tutorial 9](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-09-Find-the-slow-task) shows how to measure it.

## Do not use `delay()`

`delay()` holds the processor, and with it all tasks. Cut the callback in two at the point of the wait. The first part names the second part as the next callback and tells the scheduler how long to wait.

Instead of:

```cpp
void callback() {
  // ... first part
  delay(1000);
  // ... second part
}
```

do this:

```cpp
void callback1() {
  // ... first part
  t1.setCallback(&callback2);
  t1.delay(1000);
}

void callback2() {
  // ... second part
  t1.setCallback(&callback1);
}
```

`t1.delay()` is a method of the task, not the Arduino `delay()`. It does not wait: it moves the next run of the task, and the callback returns at once. The other tasks run during the 1000 ms.

A second way is a separate task for the second part, started with `restartDelayed()`. See [tutorial 5](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-05-Read-a-slow-sensor-without-delay).

## Do not wait in a loop

A loop such as `while (!sensorReady()) { }` is a `delay()` with no limit. Use a task that looks at the condition on each run, or a status request that a different task signals. See [tutorial 7](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-07-Wait-for-three-sensors-with-a-timeout).

The same is true for functions that wait inside. `pulseIn()` waits for a pulse, by default up to 1 second. If you must use it, give it a short timeout. A pin interrupt does the same job with no wait: see [tutorial 8](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt) and [scenario 4](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas#4-interrupt-driven-execution-support).

## Do not run long loops

Let the scheduler count the loop. The main `loop()` of the sketch already runs again and again: use it.

Instead of:

```cpp
void callback() {
  for (int i = 0; i < 1000; i++) {
    // ... one item
  }
}
```

do this:

```cpp
Task t1(TASK_IMMEDIATE, 1000, &callback, &ts, true);

void callback() {
  int i = t1.getRunCounter() - 1;
  // ... one item
}
```

or this, with an OnEnable function that prepares the loop:

```cpp
Task t1(TASK_IMMEDIATE, 1000, &callback, &ts, true, &t1On);

int i;

bool t1On() {
  i = 0;
  return true;
}

void callback() {
  // ... one item
  i++;
}
```

See [tutorial 6](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-06-Process-many-items-without-a-long-loop).

## Cut a long callback into steps

If a callback has several parts that are long together, make each part a callback and go from one to the next with [`setCallback()`](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task#void-setcallback-void-acallback):

```cpp
Task t1(TASK_IMMEDIATE, TASK_FOREVER, &step1, &ts, true);

void step1() {
  // ... first part
  t1.setCallback(&step2);
}

void step2() {
  // ... second part
  t1.setCallback(&step3);
}

void step3() {
  // ... last part
  t1.setCallback(&step1);
  t1.delay(1000);
}
```

The three steps run one after the other with no wait between them, and the other tasks get the processor between two steps. The period of 1 second comes from the `delay(1000)` in the last step.

You can also give the task an interval of 1 second and call [`forceNextIteration()`](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task#void-forcenextiteration) in steps 1 and 2, but not in step 3:

```cpp
Task t1(1000, TASK_FOREVER, &step1, &ts, true);

void step1() {
  // ... first part
  t1.setCallback(&step2);
  t1.forceNextIteration();
}

void step2() {
  // ... second part
  t1.setCallback(&step3);
  t1.forceNextIteration();
}

void step3() {
  // ... last part
  t1.setCallback(&step1);
}
```

A set of callbacks that follow each other is a state machine. See [tutorial 4](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-04-Run-a-traffic-light-as-a-state-machine).

## Give an urgent task more turns

You do not always need [priority layers](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling#task-priority-and-cooperative-multitasking-1) for a task that is urgent.

- Give the task a shorter interval. You can change the interval while the sketch runs.
- Or make two tasks with the same callback and put them at different places in the chain:

```cpp
Scheduler ts;
Task t1(20,   TASK_FOREVER, &callback1, &ts);
Task t2(1000, TASK_FOREVER, &callback2, &ts);
Task t3(20,   TASK_FOREVER, &callback1, &ts);
Task t4(1000, TASK_FOREVER, &callback4, &ts);
// in setup(), after the tasks are enabled:
t3.delay(10);
```

`t1` and `t3` call the same callback and are 10 ms apart, so `callback1` runs each 10 ms. One of the two is before `t2` in the chain and one is after it.

## Data that an interrupt handler changes

Only one callback runs at a time, but an interrupt handler can run in the middle of a callback. Data that a handler and a callback share needs care: keep the handler short, mark the shared variables `volatile`, and copy them in the callback with interrupts off. See [tutorial 8](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt).

## Measure, do not guess

Compile with `_TASK_TIMECRITICAL` and look at `getStartDelay()` and `getOverrun()` of your tasks. If no task is behind its schedule, the callbacks are short enough and there is nothing to correct. If a task is behind, find the long callback and cut it. See [tutorial 9](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-09-Find-the-slow-task).

## Libraries that wait

Frequently the wait is not in your code. It is in a library, and you see only one function call. Look for a library that has a start function and a separate read function. If you write a library, see [Creating TaskScheduler friendly libraries](https://github.com/arkhipenko/TaskScheduler/wiki/Creating-TaskScheduler---friendly-libraries).
