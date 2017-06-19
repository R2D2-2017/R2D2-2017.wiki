This page documents the method for translating coordinates in 3D space
to motor movements for the
[robot arm](https://github.com/R2D2-2017/R2D2-2017/wiki/%5BROBOARM%5D--Robot-arm).

The input for the conversion will be as follows:

- X:    The horizontal position of the hand
- Y:    The vertical position of the hand
- Yrot: The rotation of the base of the robot, on the Y-axis

```
        Y

        ^
        |
        |
        |
        |
        |
        o----------> X
        >
      ^ | v
  Yrot  <

```

- Yrot is controlled by rotation of motor 3.
- X and Y are controlled by the rotation of motors 1 and 2 together.

The arm has two arm parts and two joints that are individually
controlled by motors 1 and 2. See the schematic below:

```
               arm2
                |
                v

 joint2 -->   O-------<   <-- hand
             /
            /  <-- arm1
           /
          O   <-- joint1
        |00 | <-- motors 1 and 2, controlling joint1/joint2 (for XY positioning)
        |<0>| <-- motor 3, controlling Yrot, the rotation of the XY plane on axis Y
       ___^___
```

- Turning motor1 changes the angle of arm1 towards the ground.
- Turning motor2 changes the angle of arm2 towards the ground.
- The angle of arm2 towards the ground is entirely independent from
  rotation of motor1.

For example, rotating motor1 has the following effect:

```
        O-------<
       /
      /                         _-O-------<
     /              -->      _--
    O                      O-
  |00 |                  |00 |
  |<0>|                  |<0>|
 ___^___                ___^___
```

Rotating motor2 has the following effect:

```
        O-------<              O
       /                      / \
      /                      /   \
     /              -->     /     \
    O                      O       <
  |00 |                  |00 |
  |<0>|                  |<0>|
 ___^___                ___^___
```

Positioning with Yrot is straightforward: Motor3 directly controls
this rotation. Positioning on the XY plane is slightly more
complicated. The rest of this page documents how XY coordinates can be
translated to rotations of motor1 and motor2.

Required rotations of joint1 and joint2 (which can be directly mapped
to rotations of motor1 and motor2, respectively) can be determined
based on a given XY position as follows:

Create a triangle with arm1, arm2 and the direct line from joint1 to
the desired location as the edges. Then determine the angles of this
triangle. You can get the rotation of joint1 and joint2 from the
angles between arm1 and arm2, and the angle between arm2 and the
direct line to the destination, respectively.

The Perl script `coordinates-prototype.pl` on branch
`feat-roboarm-coordinates` can be used as a reference. Additionally, I
provide a python example further down in this document.

Example formulas:

Length of arm1:
 `A1 = 18.5`

Length of arm2:
 `A2 = 20`

Hand destination:
 `P = (10,20)`

Distance to destination from base:
 `D = sqrt(Px^2 + Py^2) = 22.36`

Slope of destination towards the ground:
 `H = atan(Py / Px) = 1.11 (63°)`

Rotation of joint1:
 `R1 = acos((A1^2 + D^2 - A2^2) / (2 * A1 * D)) + H = 121.1°`

Rotation of joint2:
 `R2 = R1 - pi + acos((A1^2 + A2^2 - D^2 ) / (2 * A1 * A2)) = 12.0°`

When R1 and R2 are known, you can get the XY position back as follows:

Position of joint2:
 `J2 = (A1 * cos(R1), A1 * sin(R1)) = (-9.6, 15.8)`

Position of the hand:
 `P = (J2x + A2 * cos(R2), J2y + A2 * sin(R2)) = (10.0, 20.0)`

Python example:

```python
# Inverse kinematics.

from math import *
A1 = 18.5
A2 = 20
P = (10,20)
D = sqrt(P[0]**2 + P[1]**2)
H = atan(P[1] / P[0])
R1 = acos((A1**2 + D**2 - A2**2) / (2 * A1 * D)) + H
R2 = R1 - pi + acos((A1**2 + A2**2 - D**2) / ( 2 * A1 * A2 ))

# Forward kinematics.

J2 = (A1 * cos(R1), A1 * sin(R1))
P = (J2[0] + A2 * cos(R2), J2[1] + A2 * sin(R2))

# P now equals the value that was initially set to it (10,20)
```
