This year, we built functions that custom our robot. Functions containing "shell" in their names are custom to our robot!
Learn more about PID controllers [here!](https://github.com/Lego-Panda/pybricks-code-2025-2026/wiki/What's-PID%3F)

- **pid**- Driving straight with PID controller. The function uses the average relative encoder* positions of both wheel motor to check distance.

- **pid_distance** - Driving straight with PID controller. The function checks how much the wheel's have turned, and not their current angle, overall better when distance is critical for small distances.

- **turn** - Turning with PID.

- **turn_one_wheel** - Turn the robot with just one wheel.
**arc** - Drive the robot while the robot curves to the wanted degree.

- **shellTurn** - Turning the shell with PID (Just 1 motor). The function knows the current position of the shell by using the relative encoder for the shell's motor and multiplying it by the shell's gear ratio.

- **turnWhileShell** - Turn the shell while the robot is also Turning.

relative encoder* - A sensor built inside motors to give the current angle. counts from 0 to infinity and 0 to -infinity