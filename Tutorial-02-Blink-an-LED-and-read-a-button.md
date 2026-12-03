# Tutorial 2: Blink an LED and read a button

[All tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials)

## The job

- Blink the on-board LED: 500 ms on, 500 ms off.
- Count the presses of a button and print the count.

**Parts:** Arduino Uno, one push button between pin 2 and GND.

## The usual solution: `delay()`

Sketch: [`Tutorial02_Button_Delay`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial02_Button_Delay)

```cpp
void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(500);                          // nothing else can run here
  digitalWrite(LED_PIN, LOW);
  delay(500);                          // or here

  // The button is read only once per second
  bool pressed = (digitalRead(BUTTON_PIN) == LOW);
  if (pressed && !wasPressed) {
    presses++;
    Serial.print(F("presses: "));
    Serial.println(presses);
  }
  wasPressed = pressed;
}
```

## How it fails

`delay(500)` holds the processor. The sketch reads the button only once per second. A press that starts and ends between two reads is lost.

**Test:** press the button 10 times, each press shorter than half a second. Compare the printed count with 10.

**Result in the simulation:** 10 presses of 150 ms, one press each 730 ms. The sketch counted 2 of 10.

## The usual fix: `millis()`

Sketch: [`Tutorial02_Button_Millis`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial02_Button_Millis)

```cpp
const unsigned long BLINK_MS  = 500;
const unsigned long BUTTON_MS = 20;

unsigned long lastBlink  = 0;          // one time stamp for each job
unsigned long lastButton = 0;
```

```cpp
void loop() {
  unsigned long now = millis();

  // Job 1: change the LED state every 500 ms
  if (now - lastBlink >= BLINK_MS) {
    lastBlink = now;
    ledOn = !ledOn;
    digitalWrite(LED_PIN, ledOn ? HIGH : LOW);
  }

  // Job 2: read the button every 20 ms
  if (now - lastButton >= BUTTON_MS) {
    lastButton = now;
    bool pressed = (digitalRead(BUTTON_PIN) == LOW);
    if (pressed && !wasPressed) {
      presses++;
      Serial.print(F("presses: "));
      Serial.println(presses);
    }
    wasPressed = pressed;
  }
}
```

This sketch works: it counted 10 of 10 in the same simulation. Nothing waits, so the two jobs do not block each other.

The cost is in the code. Each job needs a time stamp, a period and an `if` block in `loop()`. A job that must start later, stop, or run only 5 times needs more variables and more tests. `loop()` grows with each job.

## The TaskScheduler solution: one task for each job

Sketch: [`Tutorial02_Button_Tasks`](https://github.com/arkhipenko/TaskScheduler/tree/master/examples/Tutorials/Tutorial02_Button_Tasks)

```cpp
#include <TaskScheduler.h>

const uint8_t LED_PIN    = LED_BUILTIN;
const uint8_t BUTTON_PIN = 2;

// Callback prototypes
void blinkCallback();
void buttonCallback();

Scheduler ts;

// One task for each job: interval, number of runs, callback, scheduler, enabled
Task tBlink (500 * TASK_MILLISECOND, TASK_FOREVER, &blinkCallback,  &ts, true);
Task tButton( 20 * TASK_MILLISECOND, TASK_FOREVER, &buttonCallback, &ts, true);

unsigned int presses    = 0;
bool         wasPressed = false;
bool         ledOn      = false;

// Job 1: change the LED state. Runs every 500 ms
void blinkCallback() {
  ledOn = !ledOn;
  digitalWrite(LED_PIN, ledOn ? HIGH : LOW);
}

// Job 2: read the button. Runs every 20 ms
void buttonCallback() {
  bool pressed = (digitalRead(BUTTON_PIN) == LOW);
  if (pressed && !wasPressed) {
    presses++;
    Serial.print(F("presses: "));
    Serial.println(presses);
  }
  wasPressed = pressed;
}

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);   // pressed = LOW
  ts.startNow();                       // task timing starts here, at the end of setup()
}

void loop() {
  ts.execute();
}
```

What is new:

- **`Task`**: one object for each job. The arguments are the interval, the number of runs (`TASK_FOREVER` here), the callback, the scheduler, and `true` to enable the task.
- **Callbacks**: each job is a function that does its work and returns. It holds no timing code.
- **`ts.execute()`**: the only line in `loop()`. It calls each callback when its time comes.
- **`ts.startNow()`**: the task timing starts at the end of `setup()`.

The button task runs each 20 ms. This is also a simple filter for contact bounce: bounce that is shorter than 20 ms cannot give two presses.

## What to measure

**Presses counted** (simulation: 10 presses of 150 ms, one press each 730 ms):

| Sketch | Counted |
|--------|---------|
| `delay()` | 2 of 10 |
| `millis()` | 10 of 10 |
| TaskScheduler | 10 of 10 |

**Sketch size on Arduino Uno:**

| Sketch | Flash, bytes | RAM, bytes |
|--------|--------------|------------|
| `delay()` | 2368 | 191 |
| `millis()` | 2284 | 200 |
| TaskScheduler | 4554 | 317 |

The library costs about 2300 bytes of flash and about 120 bytes of RAM in this sketch.

## The limits

- **Callbacks must be short.** A `delay(500)` in `blinkCallback()` stops the button task too. The scheduler cannot stop a callback.
- **A press shorter than 20 ms can be lost.** Use a shorter interval, or an interrupt ([tutorial 8](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-08-React-to-an-interrupt)).
- **For two simple jobs, `millis()` is sufficient.** The scheduler helps more when there are many jobs, or when jobs start, stop and change their rate.

**Next:** [Tutorial 3: Beep three times and always end silent](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorial-03-Beep-three-times-and-always-end-silent)
