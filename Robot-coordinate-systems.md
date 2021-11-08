## What are they and why do we use them
In this library, the preferred way to set foot positions is not using coordinates directly (`set_leg(0, [5,2])`), but instead by adding vectors together. This makes code more readable and avoids confusion ("Which way is left?", "Where does the x axis point?"). All directions are numpy arrays of shape (3,)
## How to get a direction
To get a direction, use the `quadruped_base` inherited method called `get_dir(<direction>)`, where `<direction>` is one of the below:
## body - Relative to the robot's body
These coordinates are always in line with the robots body and are unaffected by the rotation of the robot
### `body.down`
### `body.forward`
### `body.left`
## global - Relative to the world axes
These coordinates are relative to the world axes, assuming that the robot's global z rotation is zero. For instance, setting a leg to `global.down` means that the leg will point downwards, no matter what rotation the robots body is at
### `global.down`
### `global.forward`
### `global.left`