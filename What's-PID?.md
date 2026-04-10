# Why do I need PID?
- Enhances standard drive or line follow command
- Motor backlash = inaccuracy

![PID example](https://i.ibb.co/Csn29f8k/Screenshot-2026-04-10-221251.png)

## Example:
- Goal: Keep the robot driving in a straight line
- Sensor input: Gyro
- If input is a value different from 0 (setpoint):
  - Drive the robot towards the direction where 0 is

# PID Mechanics- Driving Straight
- Setpoint = 0 (Gyro angle)
- Kp, Ki, Kd - PID Constants
- Error = target - current_gyro_angle
Integral = lastError + error
Derivative = error - lastError

Correction = (error * kp) + (Integral * ki) + (derivative * kd)

# Tuning PID constants

kp = x (Start with 0.3 - 0.7)
ki = 0
kd = 0

Too high:
Shaking and jerking around

To low:
Not doing anything or not doing much

---

next, tune the kd.
kd = x (start with 0.15 - 0.35)

Too high:
Reacting way to much to small outliers/big error

Too low:
Not noticing much change in correction speed when given large error

---

lastly, tune the ki.
kd = x (start with around 0.0001)

Too high:
Moving around really fast or making random movements

Too low:
there really is no much thing as to low for integral