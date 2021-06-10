# SMARSLab
SMARSLab is a web based interface for controlling a SMARS Quad robot, running on a Raspberry Pi Zero. SMARSLab is built using Python, Flask - a web framework for Python, and Bootstrap for making the interface look fancy.

# Controlling SMARS
The interface allows you to control the robot using buttons for:
- forwards
- backwards
- turn left
- turn right
- stand up
- sit down

There are also buttons for wiggle, clap and the middle button sets the limbs to the default position (all at 90 degrees).

# Command History
Every time a button is pressed, as well as performing the action, the action is recorded in the command history.

# Telemetry
The angle for each servo is displayed in the telemetry window - this is updated live, so you can see the angle each servo is at.