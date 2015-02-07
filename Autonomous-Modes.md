[[Home]]

**Autonomous modes** are a menu of predefined robot operations. Each mode is composed of operational blocks strung together sequentially with the intention of reaching a goal such as moving the robot from one position to another or finding an object, picking it up, and placing it in a container. Each operational block can be modified with parameters.

**Operational blocks** are a specific series of actions for the robot to perform. They can be very simple or complex combinations of multiple operational blocks.

1. **Reset** the robot to a predefined state (e.g. not moving, arms down and closed).
1. **Wait** t seconds maintaining the robot's physical current state.
1. **Move Forward** t seconds or x meters.
1. **Move Backward** t seconds or x meters.
1. **Turn Right** t seconds or x degrees.
1. **Turn Left** t seconds or x degrees.
1. **Stop** the robot. If it is moving, stop moving. Otherwise leave it in it's current state (e.g. arms up).
1. **Pick Up Tote** and raise it t seconds or x meters high. 
1. **Set Down Tote** 
1. **Pick Up Container** and raise it t seconds or x meters high.
1. **Set Down Container**
 
#### Pick Up Tote

### Autonomous Modes
#### Simple Autonomous Mode

This is the simplest mode. With the robot positioned facing the _Auto Zone_ a known distance away, move the robot into the _Auto Zone_.

1. Wait X seconds
1. Reset
1. Move Forward X seconds
1. Reset


