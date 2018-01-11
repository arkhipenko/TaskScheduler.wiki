# Latest updates to TaskScheduler
## January 10, 2018
### Testing branch updates
Testing branch pushed with 2.5.2 version updated with "bare metal" functionality:
_TASK_BARE_METAL compilation directive added, which requires forward definition of arduino-specific methods, i.e.:
```
millis()
micros()
delay()
```