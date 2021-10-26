## How custom algorithms work
A program using spot puppy code has 2 main parts:
* The custom `quadruped` - This is a class that has been extended from `spotpuppy.models.quadruped_base.quadruped`. It has overridden methods that contain custom functionality to convert high level control signals (eg `robot.is_trotting = true`) to lower level leg position control signals (eg `self.set_leg(0, [0, 5, 0])`)
* The custom control code - This is a program to send high level control signals to our custom `quadruped` (eg telling it to sit, start trotting, etc). It is the part of the program that contains RC parsing, computer vision, or lidar navigation.
The aim of `spotpuppy` is to make the custom control code not have to be any more complex than if it were controlling a much simpler robot (with wheels for instance), and to make it easy to use the same custom `quadruped` for many applications

## Custom quadruped example
Below is an example of a custom quadruped that squats, does unbalanced trotting, and simple push ups. Notice how it has no reference to particular hardware and could be theoretically used on any robot:
```
from spotpuppy.models import quadruped_base
import math, time

class quadruped(quadruped_base.quadruped):
    def __init__(self, rotation_sensor=None, servo_controller=None, bone_length=6, body_dims=[10, 10], fall_rotation_limit=0):
        quadruped_base.quadruped.__init__(self, rotation_sensor=rotation_sensor,servo_controller=servo_controller,bone_length=bone_length,body_dims=body_dims,fall_rotation_limit=fall_rotation_limit)
        self.is_squatting = False
        self.is_trotting = False
        self.is_pressing = False

    def _on_update(self):
        # posses is a list of four np.array() with x, y, z positions relative to the shoulder of each leg
        posses = self._calculate_still_positions()
        self.quad_controller.body_rotation = self.current_rotation
        o = [1,-1,-1,1]
        c = math.sin(time.time()*5)
        for l in range(4):
            if self.is_squatting:
                posses[l][1] =8 + (2*c)
            elif self.is_trotting:
                posses[l][1] =8 + (o[l]*2*c)
            elif self.is_pressing:
                if l in [0,1]:
                    posses[l] = self.get_dir("body.down")*(7 + (c*4))
                else:
                    posses[l] = self.get_dir("body.down")*4
            self.quad_controller.set_leg(l, posses[l])
```

And Below is an example script using that quadruped to perform press ups forever:
```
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