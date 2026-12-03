# Tutorial 3: Beep three times and always end silent

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

- A press of the button starts 3 beeps: 300 ms on, 300 ms off.
- A second press during the beeps stops them.
- The buzzer must be off after the beeps end, however they end.

Many jobs have this shape: do something a fixed number of times, and leave the hardware in a safe state at the end. A motor, a heater and a pump are the same case as the buzzer.

**Parts:** Arduino Uno, an active buzzer from pin 8 to GND, one push button between pin 2 and GND. With no buzzer, set `BUZZER_PIN` to `LED_BUILTIN` and look at the LED.

## The usual solution: flags and counters in `loop()`

Sketch: [`Tutorial03_Beep_Millis`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial03_Beep_Millis)

```cpp
// State of the beeps
bool          beeping    = false;
bool          buzzerOn   = false;
uint8_t       beepsLeft  = 0;
unsigned long lastChange = 0;

// State of the button
bool          wasPressed = false;
unsigned long lastSample = 0;
```

```cpp
void loop() {
  unsigned long now = millis();

  // Job 1: read the button every 20 ms
  if (now - lastSample >= BUTTON_MS) {
    lastSample = now;
    bool pressed = (digitalRead(BUTTON_PIN) == LOW);
    if (pressed && !wasPressed) {
      if (beeping) {
        beeping = false;               // stop. The buzzer pin is not changed here
        Serial.println(F("beeps stopped"));
      }
      else {
        beeping = true;                // start with the first beep
        beepsLeft = BEEPS;
        buzzerOn = true;
        digitalWrite(BUZZER_PIN, HIGH);
        lastChange = now;
        Serial.println(F("beeps started"));
      }
    }
    wasPressed = pressed;
  }

  // Job 2: the beeps
  if (beeping && now - lastChange >= BEEP_MS) {
    lastChange = now;
    if (buzzerOn) {
      buzzerOn = false;
      digitalWrite(BUZZER_PIN, LOW);
      beepsLeft--;
      if (beepsLeft == 0) {
        beeping = false;
        Serial.println(F("beeps done"));
      }
    }
    else {
      buzzerOn = true;
      digitalWrite(BUZZER_PIN, HIGH);
    }
  }
}
```

## How it fails

The sketch does not use `delay()`, and the three beeps are correct. The defect is in the path for the second press: it sets `beeping` to `false` and does not change the buzzer pin.

**Test:** press the button. Press it again while the buzzer is on.

**Result in the simulation:** the second press came 150 ms after the first one. The buzzer pin stayed HIGH until the end of the test, 3.8 seconds later.

You can correct this defect with one line. But the cause stays:

- The state of the beeps is in four variables (`beeping`, `buzzerOn`, `beepsLeft`, `lastChange`). Each path must keep all of them correct.
- Each path that ends the beeps must turn the buzzer off. When you add a path later (a timeout, an error), you must remember it again.

## The TaskScheduler solution: iterations, OnEnable, OnDisable

Sketch: [`Tutorial03_Beep_Tasks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial03_Beep_Tasks)

```cpp
// Callback prototypes
void buttonCallback();
void beepCallback();
bool beepOnEnable();
void beepOnDisable();

Scheduler ts;

Task tButton(BUTTON_MS * TASK_MILLISECOND, TASK_FOREVER, &buttonCallback, &ts, true);
// The beeps: 6 runs, one every 300 ms. Created disabled. Last two parameters: OnEnable, OnDisable
Task tBeep  (BEEP_MS * TASK_MILLISECOND,   2 * BEEPS,    &beepCallback,   &ts, false, &beepOnEnable, &beepOnDisable);
```

```cpp
// Job 1: read the button. Runs every 20 ms
void buttonCallback() {
  bool pressed = (digitalRead(BUTTON_PIN) == LOW);
  if (pressed && !wasPressed) {
    if (tBeep.isEnabled()) tBeep.disable();   // stop
    else                   tBeep.restart();   // start with the first beep
  }
  wasPressed = pressed;
}

// Job 2: the beeps. Runs 1, 3 and 5 turn the buzzer on. Runs 2, 4 and 6 turn it off
void beepCallback() {
  bool on = (tBeep.getRunCounter() % 2 == 1);
  digitalWrite(BUZZER_PIN, on ? HIGH : LOW);
}

// Runs one time when the task is enabled
bool beepOnEnable() {
  Serial.println(F("beeps started"));
  return true;                         // true: the task can start
}

// Runs one time when the task is disabled: after the last run, or by disable()
void beepOnDisable() {
  digitalWrite(BUZZER_PIN, LOW);
  Serial.println(F("beeps ended"));
}
```

What is new:

- **The scheduler counts the runs.** `tBeep` has 6 runs: on, off, on, off, on, off. `getRunCounter()` gives the number of the current run. The sketch has no counter and no time stamp of its own.
- **`restart()`** enables the task and gives it all 6 runs again. `enable()` does not give the runs back: a task that used all its runs stops again at once.
- **OnEnable** runs one time when the task is enabled. If it returns `false`, the task stays disabled. Use it to prepare the hardware or to refuse the start.
- **OnDisable** runs one time when the task is disabled: after the last run, and also when `disable()` is called. The line that turns the buzzer off is in one place for all paths.

## What to measure

**Buzzer pin after the test** (simulation: first press, second press 150 ms later, while the buzzer is on):

| Sketch | Buzzer pin after the second press |
|--------|-----------------------------------|
| Flags and counters | HIGH (the buzzer stays on) |
| TaskScheduler | LOW |

With no second press, the two sketches do the same: three beeps, then the pin is LOW.

**Sketch size on Arduino Uno:**

| Sketch | Flash, bytes | RAM, bytes |
|--------|--------------|------------|
| Flags and counters | 2296 | 200 |
| TaskScheduler | 4666 | 314 |

## The limits

- **`abort()` does not call OnDisable.** Use `disable()` or `cancel()` when the end function must run.
- **OnDisable runs only for a task that was enabled.** `disable()` on a task that is already disabled does not call it.
- **A reset or a loss of power calls nothing.** Set safe pin states in `setup()` too.
- **OnDisable comes one scheduler pass after the last run**, not one interval later. In this sketch the pin is already LOW after run 6.
- **A press shorter than 20 ms can be lost**, as in [tutorial 2](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-02-Blink-an-LED-and-read-a-button).

**Next:** [Tutorial 4: Run a traffic light as a state machine](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-04-Run-a-traffic-light-as-a-state-machine)
