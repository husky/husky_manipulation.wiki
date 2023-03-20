The following pages will guide you in setting up all software required to interface with the Franka Panda or FR3 (Franka Research 3) robotic arms on the Husky.

# Franka Panda
## Installing Franka ROS and libfranka
Unlike newer models, all of the Franka Panda's software can be installed via ROS packages:
`sudo apt install ros-noetic-franka-ros`
This will install `franka_ros` (version 0.10.1) and `libfranka` (version 0.9.2).

## Environment Variables
```bash
export HUSKY_FRANKA_MODEL=panda
export HUSKY_FRANKA_XYZ="0.41
```

# Franka FR3

# Common Description, Launch, and MoveIt! Configuration