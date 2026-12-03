# Tutorial 10: Save power on a battery device

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

- One time each second read a sensor and flash an LED for 20 ms.
- The device runs from a battery, so the processor must not work when there is nothing to do.

**Parts:** an AVR board (Arduino Uno, Nano, Pro Mini). A signal on A0, or nothing connected.

**We did not measure the sketches of this tutorial on a board.** The numbers below come from the source of the library and from a simulation. The sketches print the values that you can compare on your board.

## The usual solution: a loop that never rests

Sketch: [`Tutorial10_Battery_Millis`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial10_Battery_Millis)

```cpp
void loop() {
  unsigned long now = millis();
  passes++;

  // Job 1: read the sensor and start the flash, one time each second
  if (now - lastRead >= READ_MS) {
    lastRead = now;
    int value = analogRead(SIGNAL_PIN);
    digitalWrite(LED_PIN, HIGH);
    ledOn = true;
    ledOnAt = now;
    Serial.print(F("value: "));
    Serial.print(value);
    Serial.print(F("  loop passes in the last second: "));
    Serial.println(passes);
    passes = 0;
  }

  // Job 2: end the flash
  if (ledOn && now - ledOnAt >= FLASH_MS) {
    ledOn = false;
    digitalWrite(LED_PIN, LOW);
  }
}
```

## How it fails

The sketch is correct. It does its work in a very small part of each second. In the rest of the time `loop()` runs again and again, and each pass only compares two times. The processor is awake all the time.

The sketch prints how many times `loop()` ran in the last second. On a board this is a large number: it depends only on the speed of the processor.

To make the processor sleep in this sketch, you must write the sleep code yourself, and you must know at which point of `loop()` no job is due.

## The TaskScheduler solution: sleep when no task is due

Sketch: [`Tutorial10_Battery_Tasks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial10_Battery_Tasks)

```cpp
#define _TASK_SLEEP_ON_IDLE_RUN        // sleep after a pass with no work
#define _TASK_TIMECRITICAL             // only for the sleep time in the printed line
#include <TaskScheduler.h>
```

```cpp
// Job 1: read the sensor and start the flash. Runs one time each second
void readCallback() {
  int value = analogRead(SIGNAL_PIN);
  digitalWrite(LED_PIN, HIGH);
  tLedOff.restartDelayed(FLASH_MS * TASK_MILLISECOND);

  // Time in sleep against all the time since the last reset, both in microseconds
  unsigned long total = ts.getCpuLoadTotal();
  unsigned long sleep = ts.getCpuLoadIdle();

  Serial.print(F("value: "));
  Serial.print(value);
  Serial.print(F("  loop passes in the last second: "));
  Serial.print(passes);
  Serial.print(F("  time in sleep, percent: "));
  Serial.println(total >= 100 ? sleep / (total / 100) : 0);
  passes = 0;
  ts.cpuLoadReset();
}

// Job 2: end the flash. Runs one time, 20 ms after job 1
void ledOffCallback() {
  digitalWrite(LED_PIN, LOW);
}
```

What is new:

- **`_TASK_SLEEP_ON_IDLE_RUN`** is the only change that the sleep needs. The scheduler already knows if a task ran in a pass. After a pass in which no callback ran, it calls a sleep function.
- **On an AVR board** the sleep function of the library puts the processor into idle sleep. Each interrupt wakes it. The timer of `millis()` gives an interrupt about each millisecond, so the scheduler looks at the tasks about 1000 times each second and sleeps between the looks.
- **`_TASK_TIMECRITICAL`** is here only for the printed line: with it the scheduler adds up the time in sleep (`getCpuLoadIdle()`).
- **The flash of the LED** uses the method of [tutorial 5](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-05-Read-a-slow-sensor-without-delay): `tLedOff` runs one time, 20 ms after the LED goes on.

## What to measure

- **Loop passes in a second.** Both sketches print this value. For the first sketch expect a large number. For the task sketch expect about 1000: one pass for each timer interrupt. In the simulation, with a stand-in for the sleep of an AVR processor, the task sketch made 979 passes in a second.
- **Time in sleep.** The task sketch prints the part of the time that the processor was in the sleep function.
- **The current.** Measure the current of your board with a meter for each sketch. This is the number that matters for the battery. The printed values show how long the processor sleeps. They do not show the current: the other parts on the board draw current too.

**Sketch size on Arduino Uno:**

| Sketch | Flash, bytes | RAM, bytes |
|--------|--------------|------------|
| Loop that never rests | 2398 | 201 |
| TaskScheduler | 5706 | 350 |

## Other boards

The library selects the sleep function for the board when the sketch is built:

| Board | What the sleep function of the library does |
|-------|---------------------------------------------|
| AVR | Idle sleep until the next interrupt |
| Teensy, STM32F1 (libmaple core) | Waits for the next interrupt (`wfi` instruction) |
| ESP8266 | Calls `delay(1)` after a short pass |
| MSP432 | Calls `delay(1)` |
| MSP430 | Calls `sleep(1)` |
| ESP32 and all other boards | Nothing |

- **Your own sleep function:** give it to the scheduler with [`setSleepMethod()`](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler#void-setsleepmethodsleepcallback-acallback). See the example `Scheduler_example23_IDLE_Callback`.
- **Boards with FreeRTOS (ESP32):** use the option `_TASK_TICKLESS`. After each pass `getNextRun()` gives the time until the next task is due, and the thread of the scheduler can sleep for that time. See the example `Scheduler_example28_Tickless`.

## The limits

- **Idle sleep stops only the processor.** The timers and the other parts of the chip stay on, so the saving is limited. Deeper sleep modes save more, but they stop `millis()`, and with it the time of all tasks. See the note on sleep on the [Concept](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling) page.
- **The processor wakes about 1000 times each second**, also when the next task is a second away.
- **One task with `TASK_IMMEDIATE` that runs all the time prevents the sleep**, because no pass is idle ([tutorial 6](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-06-Process-many-items-without-a-long-loop)).
- **No sleep with microsecond resolution.** The option `_TASK_MICRO_RES` turns `_TASK_SLEEP_ON_IDLE_RUN` off.
- **A task version without the option does not sleep.** It is a loop that never rests, as the first sketch.

**Next:** [Tutorial 11: Share data without locks on ESP32](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-11-Share-data-without-locks-on-ESP32)
