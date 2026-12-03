# Tutorial 4: Run a traffic light as a state machine

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

- A traffic light: green 5 s, yellow 2 s, red 5 s, and again.
- A press of the pedestrian button during green ends the green phase at once.
- A wait LED shows that the press was seen. It goes off when the red phase ends.

A device that goes through a fixed set of states is a state machine. A washing program, a charger and a door lock have the same shape.

**Parts:** Arduino Uno, a red LED on pin 10, a yellow LED on pin 9, a green LED on pin 8 (each with a resistor to GND), one push button between pin 2 and GND. The wait LED is the on-board LED. The sketches also run with the button only: they print each change with its time.

## The usual solution: a chain of `delay()` calls

Sketch: [`Tutorial04_TrafficLight_Delay`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial04_TrafficLight_Delay)

```cpp
void checkButton() {
  if (digitalRead(BUTTON_PIN) == LOW && !walkRequest) {
    walkRequest = true;
    digitalWrite(WAIT_LED_PIN, HIGH);
    Serial.print(millis());
    Serial.println(F(" ms: walk request"));
  }
}
```

```cpp
void loop() {
  setLights(false, false, true);
  Serial.print(millis());
  Serial.println(F(" ms: green"));
  checkButton();
  if (!walkRequest) delay(GREEN_MS);   // the button is not read during this time

  setLights(false, true, false);
  Serial.print(millis());
  Serial.println(F(" ms: yellow"));
  delay(YELLOW_MS);

  setLights(true, false, false);
  Serial.print(millis());
  Serial.println(F(" ms: red"));
  delay(RED_MS);

  walkRequest = false;
  digitalWrite(WAIT_LED_PIN, LOW);
}
```

## How it fails

The light is correct. The button is not: the sketch reads it one time, at the start of green. During the three `delay()` calls nothing reads it.

**Test:** press the button for a moment during the green phase.

**Result in the simulation:** a press of 150 ms, 2 seconds after the start of green. The sketch printed no walk request, and green ended after the full 5 seconds.

To correct it with `millis()`, you write a state variable, a time stamp and a `switch` in `loop()`. That works. The states are then cases of one function, and the time of each state is in your code.

## The TaskScheduler solution: one callback for each state

Sketch: [`Tutorial04_TrafficLight_Tasks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial04_TrafficLight_Tasks)

```cpp
// Callback prototypes
void greenCallback();
void yellowCallback();
void redCallback();
void endOfRedCallback();
void buttonCallback();

Scheduler ts;

// The light: starts in the green state. Each callback sets the time to the next run
Task tLight (TASK_IMMEDIATE,               TASK_FOREVER, &greenCallback,  &ts, true);
Task tButton(BUTTON_MS * TASK_MILLISECOND, TASK_FOREVER, &buttonCallback, &ts, true);
```

```cpp
// State 1: green
void greenCallback() {
  setLights(false, false, true);
  greenNow = true;
  Serial.print(millis());
  Serial.println(F(" ms: green"));
  tLight.setCallback(&yellowCallback);          // the next state
  tLight.delay(GREEN_MS * TASK_MILLISECOND);    // the time in this state
}

// State 2: yellow
void yellowCallback() {
  setLights(false, true, false);
  greenNow = false;
  Serial.print(millis());
  Serial.println(F(" ms: yellow"));
  tLight.setCallback(&redCallback);
  tLight.delay(YELLOW_MS * TASK_MILLISECOND);
}

// State 3: red
void redCallback() {
  setLights(true, false, false);
  Serial.print(millis());
  Serial.println(F(" ms: red"));
  tLight.setCallback(&endOfRedCallback);
  tLight.delay(RED_MS * TASK_MILLISECOND);
}

// End of red: clear the walk request and go to green at once
void endOfRedCallback() {
  walkRequest = false;
  digitalWrite(WAIT_LED_PIN, LOW);
  tLight.setCallback(&greenCallback);
  tLight.forceNextIteration();
}

// The button. Runs every 20 ms, also during a light phase
void buttonCallback() {
  bool pressed = (digitalRead(BUTTON_PIN) == LOW);
  if (pressed && !wasPressed && !walkRequest) {
    walkRequest = true;
    digitalWrite(WAIT_LED_PIN, HIGH);
    Serial.print(millis());
    Serial.println(F(" ms: walk request"));
    if (greenNow) tLight.forceNextIteration();  // end the green phase now
  }
  wasPressed = pressed;
}
```

What is new:

- **The callback is the state.** The light is one task. `setCallback()` names the function for the next run. The task itself remembers which state comes next.
- **`tLight.delay()` is not the Arduino `delay()`.** It does not wait. It tells the scheduler when to run this task the next time, and the callback returns at once.
- **The button task runs each 20 ms during all phases**, because no callback holds the processor.
- **`forceNextIteration()`** makes the task due now. The button uses it to end the green phase: the scheduler then calls the callback of the next state, which is yellow.

## What to measure

**The same press in the two sketches** (simulation: a press of 150 ms, 2 seconds after the start of green):

| Sketch | Walk request seen | Green ended after |
|--------|-------------------|-------------------|
| Chain of `delay()` | no | 5 s |
| TaskScheduler | yes, in less than 20 ms | 2 s |

With no press the two sketches give the same times: yellow at 5 s, red at 7 s, green again at 12 s.

**Sketch size on Arduino Uno:**

| Sketch | Flash, bytes | RAM, bytes |
|--------|--------------|------------|
| Chain of `delay()` | 2730 | 189 |
| TaskScheduler | 5086 | 316 |

## The limits

- **A `switch` with `millis()` also works.** The task version gives you one function for each state and keeps the time in the scheduler. It does not do something that plain code cannot do.
- **The task does not tell you its state.** The sketch keeps one flag, `greenNow`, because the button must know if the light is green.
- **With many states and many transitions**, a table of states can be easier to read than many callbacks.
- **The times are not exact.** A state starts when it is due or a little later, after the callback that runs at that moment returns.
- **A press shorter than 20 ms can be lost**, as in [tutorial 2](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-02-Blink-an-LED-and-read-a-button).

**Next:** [Tutorial 5: Read a slow sensor without `delay()`](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-05-Read-a-slow-sensor-without-delay)
