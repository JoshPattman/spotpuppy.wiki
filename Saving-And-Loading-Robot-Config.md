## The Purpose of Saving and Loading Robot Config
The `spotpuppy` package uses config files to specify the calibration and tuning parameters for a robot. It creates a directory (for instance `./robot_config`) which contains 3 files: `./robot_config/leg_cal.json`, `./robot_config/.json`, and `./robot_config/servo_map.json`. Below is an explanation for each:
### `leg_cal.json`
This file contains json for 4 legs: `FL`, `FR`, `BL`, `BR` (F means front, B means back, L means left, R means right). Each of these legs have 3 parts:
* `Inverse axis` - Setting any of the fields in this to true inverts that axis for that leg. Y inversion does not work
* `Offsets` - Changing any of these values adds an angle offset in degrees to that joint
* `Reverse_Servo` - Setting these to true will reverse the servo at that joint. To reverse the hip Z (sideways) servo, you must invert the Z axis for that leg

## Example code for creating / saving a model then loading it again

```python
from spotpuppy.utils import json_serialiser
from spotpuppy.models import basic_quadruped

# Creating a new robot config directory ./example_robot
q = basic_quadruped.quadruped()
json_serialiser.save_robot(q, "example_robot")

# Loading the robot config from that directory into a new robot
q2 = basic_quadruped.quadruped()
json_serialiser.load_into_robot(q, "example_robot")
```