## What are spotpuppy quadrupeds?
A spotpuppy quadruped is the abstracted control code for any quadruped. They are not bound to particular hardware, but instead communicate over common interfaces (`servo_controller` and `rotation_sensor`). They are responsible for running the control algorithms of the robot (such as gaits), but do directly run code for path finding, joysticks, etc. Instead they can take in high level control signals from your code (usually in another file).

## Example
For example, a project using a ps4 controller would contain at least these files:
* `<custom_quadruped>.py` -> this is the algorithm for walking, but cannot be run directly as a script. i.e. This contains the logic for a trotting gait, but does not choose how fast to trot or in which direction.
* `<control_code>.py ->` this code will take the ps4 controller inputs, and sends control signals like `set_speed(x, y)` to an instance of `<custom_quadruped>.py`. It does not deal with any feet positions or balancing
* `robot_config.rbt` -> this is a directory containing config files for the robot, such as a mapping of each joint to a physical output servo, and which servos should be inverted.


## Writing a custom quadruped
All spotpuppy quadrupeds inherit from the base class `spotpuppy.models.quadruped_base.quadruped`. This gives them basic functionality, but comes with no gaits or control code; you must write this yourself.

Below is an example of a custom quadruped that can do push ups. Notice how it has no reference to particular hardware and could be theoretically used on any robot:
```python
from spotpuppy.models import quadruped_base
import math, time

class quadruped(quadruped_base.quadruped):
    def __init__(self, rotation_sensor=None, servo_controller=None, bone_length=6, body_dims=[10, 10], fall_rotation_limit=0):
        quadruped_base.quadruped.__init__(self, rotation_sensor=rotation_sensor,servo_controller=servo_controller,bone_length=bone_length,body_dims=body_dims,fall_rotation_limit=fall_rotation_limit)
        self.is_pressing = False

    def _on_update(self):
        if self.is_pressing:
            c = math.sin(time.time() * 5)
            for l in range(4):
                if l in [0, 1]:
                    self.quad_controller.set_leg(self.get_dir("body.down") * (7 + (c * 4)))
                else:
                    self.quad_controller.set_leg(self.get_dir("body.down") * 4)
        else:
            self.quad_controller.set_all_legs(self._calculate_still_positions())
```

And Below is an example script using that quadruped to perform press ups forever. Notice how the hardware is mentioned in this script (`servokit_servo_controller`), but it could easily be switched for different hardware:
```python
import time
from spotpuppy.servo.servokit_servo_controller import controller
from spotpuppy.utils import json_serialiser
from model import quadruped

s = controller()
q = quadruped(servo_controller=s)
json_serialiser.load_into_robot("robot_config.rbt", q)

q.is_pressing = True

while True:
    q.update()
    time.sleep(0.01)
```

