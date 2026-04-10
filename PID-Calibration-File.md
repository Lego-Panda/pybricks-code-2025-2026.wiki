In the [Auto Calibration File](https://github.com/Lego-Panda/pybricks-code-2025-2026/blob/code-for-cr/auto_calibration.py) there are 3 functions.
Each function assist with the tuning part of the PID controller.

auto_tune_turn: auto tune the PID's Kp, Ki and Kd for turning precisely. For better percision, use different values for the turn function from the normal straight PID. something like turnKp, turnKi, turnKd.

auto_tune_straight_precision: auto tune the PID's Kp, Ki and Kd for moving straight precisely.

auto_tune_shell: auto tune the PID's Kp, Ki and Kd for turning the shell precisely. For better percision, use different values for the turn function from the normal straight PID. something like shellKp, shellKi, shellKd.

All of these functions work the same. They find the largest Kp value (when the robot has a constant error/wobble) called "Ku" and they find the time from each error called "Tu"