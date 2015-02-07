Camera Settings
===============

Camera Angle: `51.50219228499263`

Filtering
=========

I wrote some code to "randomly" calibrate the robot's HSV filtering parameters until it got a good contrast. I have 2 sets:

Set 2
-----

This set seems to work best.
```
H: 34 - 60
S: 57 - 259
V: 64 - 254
```

Set 1
-----

This set was made without using "hey, what if I" methodology.
```
H: 27 - 50
S: 64 - 257
V: 52 - 254
```