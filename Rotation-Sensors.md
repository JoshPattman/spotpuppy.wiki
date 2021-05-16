## How `spotpuppy.rotation.<sensortype>.sensor` works
All sensors inherit from `spotpuppy.rotation.rotation_sensor_base.sensor`, which contains the vasic behaviour of a rotation sensor. Every sensor can override 3 functions:
* `__init__()` (Constructor)
* `update()` (called every time the robot updates which may not necessarily be a fixed time loop)
* `calibrate()` (can be called to center the accelerometers and calibrate the gyros)
\
\
For code to get the rotation of a sensor, it can call `get_angle()`, which returns a numpy arrap of shape `(2,)` (x and z rotation). Sensors do not bother with y rotation (around the vertical axis).
## How to support a custom sensor
You may choose to use a sensor that has not yet been included in the library. To do this, you must create a custom `sensor` class to supply to the quadruped. This class must inherit from `spotpuppy.rotation.rotation_sensor_base.sensor`. An example is shown below:
```python
# You must import the below to inherit from
from spotpuppy.rotation import rotation_sensor_base

# The below is just an example package and has no function
from my_accelerometer_package import get_accelerometer_angle, calibrate_my_sensor

# Create your class and inherit from rotation_sensor_base.sensor
class example_sensor(rotation_sensor_base.sensor):

    # The __init__ function can have additional values (here show_console_debug is added), but it should still call the superclass constructor
    def __init__(self, inverse_x=False, inverse_z=False, show_console_debug=False):
        rotation_sensor_base.sensor.__init__(self, inverse_x=inverse_x, inverse_z=inverse_z)
        # Below is a custom variable for this sensor
        self.show_console_debug = show_console_debug

    # Update is where the logic of getting the rotation happens
    # In this case get_accelerometer_angle() is called, assuming it retuns a list with 2 elements
    # A debug message is also printed if this class has show_console_deb set to True
    def update(self):
        self.rotation = np.array(get_accelerometer_angle())
        if self.show_console_debug:
            print("Current angle is %s"%self.rotation)

    # Calibrate can take as much time as it needs, as it will only be run once, and never in the loop
    def calibrate(self):
        calibrate_my_sensor()
```
