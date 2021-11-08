## What are servo controllers and why do we use them?
In the spotpuppy library, servo controllers are a way of making a standardized interface between the robot algorithm and the servos (these do not necessarily have to be servos (they can be any type of actuator), but they are called servo controllers as i originally used only servos in my robots). The reason that the library uses these is because it makes it easy to move code between two mechanically different robots, as you only need to change one or two lines of code to get the quadruped to output different control signals. The library contains some built in servo controllers, but as with many other modules in spotpuppy, it is simple to create your own (for example a controller for a custom brushless leg control board).
## How to support a custom servo controller
Below is an example of a custom servo controller. This controller simply prints to the console its servo rotations when a servo is set

```python
from . import servo_controller_base

class controller(servo_controller_base.controller):
    def __init__(self, servokit_channels=16):
        servo_controller_base.controller.__init__(self)

    def set_servo(self, leg, joint, value):
        svo_num = self.servo_mapping[leg][joint]
        if svo_num == -1:
            print("That servo was not mapped to an an output channel")
        print("Setting servo", svo_num, "to", value)

    def set_head(self, value):
        if self.head_servo == -1:
            print("That servo was not mapped to an an output channel")
        print("Setting head servo to", value)

    def set_tail(self, value):
        if self.tail_servo == -1:
            print("That servo was not mapped to an an output channel")
        print("Setting tail servo to", value)
```

## About servo mappings
Every servo controller inherits a 2d list called servo_mapping. This is designed to map the 2d position of a joint (leg_num, joint_num) to a number (or channel). This is useful as many servo control boards have servos plugged into numbered pins. Do not change the servo map in code, as it is loaded in from the `servo_map.json` file