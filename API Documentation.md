This is an API Documentation for EUCSerialInterface.

During development changes may occur.

# Functions, that are present in every model, and are the same
```cpp
.tick(); // Explained in Getting Started page
.setCallback(); // Sets callback
.setRideRigidity(); // Sets ride rigidity. Ardguments may vary depending on a unicycle model
.calibrateAlignment(); // Calibrates alignment
.setAlarms(); // Sets alarms, like beeping on certain speed
```
# Functions, that are exclusive for some devices:

## MCM2
```cpp
.enable6kmhTiltback(); // Self-explanatory
.disable6kmhTiltback(); // Self-explanatory too
.beep(); // I think I don't need to explain it? :D
```

## M0
```cpp
.enable6kmhTiltback(); // Self-explanatory
.disable6kmhTiltback(); // Self-explanatory too
.beep(); // I think I don't need to explain it? :D
```