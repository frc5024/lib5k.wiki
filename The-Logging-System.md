When developing control system code, it is very important to keep logs of everything that happens on the system. This way, if anything goes wrong, the software developers have information on what was happening at the time of the issue. Lib5K has a custom logging system built-in that is specifically designed for use in the FRC competition environment.

## Key features of the Lib5K logger

The Lib5K logger (RobotLogger) is designed around the idea of caching and bursting data. The logger runs in its own thread at 20hz, and will cache all logs printed between periods, then bust print them to NetConsole and to the robot's session logs.

The main reason we log this way instead of just using something like [log4j](https://logging.apache.org/log4j/2.x/) or print statements is: we try to never block the main thread with IO that is not absolutely critical to gameplay. Also, if for some reason, the logger crashes, it won't take out the main thread, so gameplay can continue without interruption.

## Producing logs from your code

To write a log from your code, you just need to call one function:

```java
RobotLogger.getInstance().log("This is my log message");
```

If you are looking for a little extra functionality, the following methods are also available. To log some data, combine the log method with [`String.format`]():

```java
RobotLogger.getInstance().log(String.format("I am a %d programmer", 1337));
```

To skip the logging cache, use the following. Only ever do this if logging from the Robot constructor. Everything else should use the cache.

```java
RobotLogger.getInstance().log("This is my really important log message", Level.kRobot);
```

These are the available log levels:

```java

// Standard log levels
RobotLogger.getInstance().log("This is my debug message", Level.kDebug);
RobotLogger.getInstance().log("This is my info message", Level.kInfo);
RobotLogger.getInstance().log("This is my warning message", Level.kWarning);

// Log levels for special uses (mostly used internally in Lib5K)
RobotLogger.getInstance().log("This is my non-cached message", Level.kRobot);
RobotLogger.getInstance().log("This is my critical library message", Level.kLibrary);
```

## Analyzing logs in real time

## Robot sessions

All file management inside of Lib5K is built around the concept of "sessions". The idea is that, every time the robot turns on, a new timestamped folder is created. By calling the helper functions in the [`FileManagement`](https://github.com/frc5024/lib5k/blob/master/utils/src/main/java/io/github/frc5024/lib5k/utils/FileManagement.java) class, robot code can read and write files to the latest session folder, and everything will end up automatically being neatly organized and timestamped in the background.

The reason we do this is simple. Think of the following scenario: We have some code that saves a CSV file containing a robot's flywheel velocity and the goal velocity for a ball shooter. Everything is going fine at an event until suddenly, one match, we miss every single one of our shots, as they are all going too high. To debug this, all a developer needs to do is, once the robot gets off the field, unmount the robot's USB stick, and open up the latest folder (timestamped with the start of the match). In this folder, there is all the logs from the most recent match, including the shooter CSV file. Insure this file we discover that an integer overflow is causing the shooter to spin up to an unachievable rate.

If we didn't do this session system, the team member would have had to spend a large amount of time scrolling through a massive log of the entire event trying to find the correct match and data.

## The robot USB stick

In order to make use of the logging functionality, all robots must have 1 USB drive plugged into one of the RoboRIO's USB ports. The FileManagement software will automatically find the USB and create a "sessions" folder in it to store all session info. If two USBs are found, the one mounted at `/media/sda1` will be used. For information on UNIX filepaths and mounting, see [here](https://linuxize.com/post/how-to-mount-and-unmount-file-systems-in-linux/). (The RoboRIO will automatically mount any attached USB when it boots)

## Downloading logs after a game