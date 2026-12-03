# Tutorial 8: React to an interrupt

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

- A sensor gives pulses on an interrupt pin: a flow meter, a wheel sensor, a button.
- Count each pulse.
- When pulses come, turn the LED on for 200 ms and print the count.

**Parts:** Arduino Uno, one push button (or a pulse source) between pin 2 and GND.

## The usual solution: all the work in the interrupt handler

Sketch: [`Tutorial08_Interrupt_InHandler`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial08_Interrupt_InHandler)

```cpp
volatile unsigned long pulses = 0;

// Interrupt handler: it does all the work. This is the problem
void pulseHandler() {
  pulses = pulses + 1;
  digitalWrite(LED_PIN, HIGH);
  Serial.print(F("pulses: "));
  Serial.print(pulses);
  Serial.print(F("  at ms: "));
  Serial.println(millis());            // millis() does not count in the handler
  delay(200);                          // delay() does not work in the handler
  digitalWrite(LED_PIN, LOW);
}

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  pinMode(PULSE_PIN, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(PULSE_PIN), pulseHandler, FALLING);
}
```

## How it fails

The [Arduino reference for `attachInterrupt()`](https://docs.arduino.cc/language-reference/en/functions/external-interrupts/attachInterrupt/) says:

> Inside the attached function, `delay()` won't work and the value returned by `millis()` will not increment. Serial data received while in the function may be lost.

So in this sketch:

- `delay(200)` does not wait 200 ms, so the LED time is wrong.
- `millis()` does not advance while the handler runs. The handler cannot use it to measure time.
- While the handler runs, all other interrupts wait. This includes the timer interrupt that counts `millis()`.

What you see on the LED and on the serial monitor depends on the board. We did not measure this sketch.

## The TaskScheduler solution: the handler stores, a task works

Sketch: [`Tutorial08_Interrupt_Tasks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial08_Interrupt_Tasks)

```cpp
Scheduler ts;

Task tEvent (POLL_MS * TASK_MILLISECOND, TASK_FOREVER, &eventCallback,  &ts, true);
Task tLedOff(TASK_IMMEDIATE,             TASK_ONCE,    &ledOffCallback, &ts, false);

// Shared with the interrupt handler. Tasks read them with interrupts off
volatile unsigned long isrPulses     = 0;   // pulses since the last read
volatile unsigned long isrLastMicros = 0;   // time of the last pulse

unsigned long pulses = 0;                   // total. Used by the tasks only

// Interrupt handler: store the facts and return
void pulseHandler() {
  isrPulses     = isrPulses + 1;
  isrLastMicros = micros();
}

// Runs every 5 ms: take the values from the handler and do the work
void eventCallback() {
  // A 4-byte value is not read in one step on an 8-bit board.
  // Interrupts are off for the copy, so the handler cannot change it half way
  noInterrupts();
  unsigned long newPulses  = isrPulses;
  unsigned long lastMicros = isrLastMicros;
  isrPulses = 0;
  interrupts();

  if (newPulses == 0) return;          // no pulse: nothing to do

  unsigned long reaction = micros() - lastMicros;
  pulses += newPulses;

  digitalWrite(LED_PIN, HIGH);
  tLedOff.restartDelayed(LED_ON_MS * TASK_MILLISECOND);

  Serial.print(F("pulses: "));
  Serial.print(pulses);
  Serial.print(F("  new: "));
  Serial.print(newPulses);
  Serial.print(F("  reaction, us: "));
  Serial.println(reaction);
}

// Runs once, 200 ms after the last group of pulses
void ledOffCallback() {
  digitalWrite(LED_PIN, LOW);
}
```

What is new:

- **The handler has two statements.** It counts the pulse, stores the time and returns.
- **`tEvent` runs each 5 ms.** It takes the values from the handler. If there are new pulses, it does the slow work: the LED and the serial output.
- **`tLedOff` turns the LED off.** `restartDelayed()` starts it 200 ms after the last pulses. No callback waits.
- **Shared values need care.** The two shared variables are `volatile`. The task copies them with interrupts off, because an 8-bit board reads a 4-byte value in more than one step.

A push button bounces: one press can give more than one pulse. The sketch shows this as, for example, `new: 3`. No pulse is lost.

## What to measure

The sketch prints `reaction, us`: the time from the last pulse to the start of the work.

**Result in the simulation** (7 pulses in 4 groups):

| Measurement | Result |
|-------------|--------|
| Pulses counted | 7 of 7 |
| Reaction time | below 5 ms (longest: 4.4 ms) |
| LED on time, one group of pulses | 200 to 205 ms |

- The reaction time is between zero and the interval of `tEvent` (5 ms), plus the time of a callback that runs at that moment.
- The LED stays on longer when new pulses come before the 200 ms end, because each group starts the 200 ms again.

**Sketch size on Arduino Uno:**

| Sketch | Flash, bytes | RAM, bytes |
|--------|--------------|------------|
| Work in the handler | 2580 | 196 |
| TaskScheduler | 5246 | 329 |

## A faster reaction

- **Shorter interval:** set `POLL_MS` to 1. The reaction time is then between zero and 1 ms, plus the time of a callback that runs at that moment.
- **Direct call:** on AVR boards an interrupt handler can call a Task method directly, for example `forceNextIteration()`. Keep such calls rare: the scheduler does not turn interrupts off while it updates a task. On ESP8266 and ESP32 see the `_TASK_ISR_SUPPORT` option on the [Concept](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling) page. With an RTOS see [Using `_TASK_THREAD_SAFE`](https://github.com/arkhipenko/TaskScheduler/wiki/Using-_TASK_THREAD_SAFE-Compile-Option).

## The limits

- **The reaction is not immediate.** If an output must change in microseconds, change it in the handler and leave all other work to the task.
- **Only the time of the last pulse is stored.** If you need the time of each pulse, the handler must store them in a small buffer.
- **The rules for data shared with a handler stay.** Cooperative scheduling removes conflicts between tasks. It does not remove conflicts between a task and an interrupt handler.

**Next:** [Tutorial 11: Share data without locks on ESP32](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-11-Share-data-without-locks-on-ESP32)
