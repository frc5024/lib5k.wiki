All code **must** use the following SI units:
 - Meters
 - Degrees
 - Rotations-per-minute (RPM)
 - Kg
 - Joules
 - Milliseconds
 - Hertz
 - Volts
 - Amperes


## The exceptions

Due to the fact that the Raider Robotics build, design, and mechanical teams use Imperial measurements, we must sometimes include them in our code. When dealing with robot measurements such as:
 - Chassis size
 - Wheel radius

these measurements must be written in the `RobotConstants` (sometimes called `RobotConfig`) file, and converted in that file. For example, if I had the radius of a wheel, and I was putting it in our code, I would add the following to `RobotConstants`:
```java
public static final double WHEEL_RADIUS = Units.inchesToMeters(3.0);
```

This way, the only file that knows about imperial measurements is `RobotConstants`, and everything else sees the converted measurement in meters.