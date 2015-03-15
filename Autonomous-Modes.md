[[Home]]

**Autonomous modes** are a menu of predefined robot operations. Each mode is composed of operational blocks strung together sequentially with the intention of reaching a goal such as moving the robot from one position to another or finding an object, picking it up, and placing it in a container. Each operational block can be modified with parameters.

**Operational blocks** are a specific series of actions for the robot to perform. They can be very simple or complex combinations of multiple operational blocks.

1. **Reset** the robot to a predefined state (e.g. not moving, arms down and closed).
1. **Wait** t seconds maintaining the robot's physical current state.
1. **Move Forward** t seconds or x meters.
1. **Move Backward** t seconds or x meters.
1. **Turn** x degrees.
1. **Pick Up Tote** and raise it t seconds or x meters high. 
1. **Set Down Tote** 
1. **Pick Container Up** and raise it t seconds or x meters high.
1. **Set Container Down**
 
#### Pick Up Tote

### Autonomous Modes
#### Mode A1: NoOp 

This is the simplest mode. The robot performs no operation. It is the embodiment of the "sound of one hand clapping".

#### Mode A2: Move Forward into _Auto Zone_

With the robot positioned facing the _Auto Zone_, with it's back to the _Alliance Wall_, move the robot into the _Auto Zone_.

1. Move Forward X seconds

#### Mode B1: Pull _Tote_ into _Auto Zone_

With the robot positioned facing the _Alliance Wall_, with it's back to the _Auto Zone_, grab a _Tote_ and back the robot into the _Auto Zone_.

1. Open Arms
1. Move Forward X seconds
1. Close Arms
1. Back Up X seconds

#### Mode B2: Pickup _Container_ for _Trash_

With the robot positioned facing the _Alliance Wall_, with it's back to the _Auto Zone_, grab a _Container_ and lift, then position to accept _Trash_. 

1. Open Arms
1. Move Forward X seconds
1. Lift Arms X units high
1. Close Arms
1. Lift Arms X units high
1. Move Forward X seconds
