# Introduction
This tutorial will show you how to create a simple robot with a drivetrain consisting of a left and a right motor that can be controlled using tank drive.  It will also demonstrate how we will be structuring code in 2016 and possibly future years.

This tutorial assumes you already have eclipse set up with wpilib plugins.  If you need help doing that, see [the FRC tutorial](http://wpilib.screenstepslive.com/s/4485/m/13809/l/145002-installing-eclipse-c-java).

# Creating a project
In eclipse go to File -> New -> Other... and then select "Robot Java Project" under "WPILib Robot Java Development".

![](http://imgur.com/exK8jHB.png)
![](http://imgur.com/GC1wCQG.png)

In the dialogue box that pops up, enter a name for your robot, and select "Command-Based Robot".  You can leave everything else on the page as the default.

![](http://i.imgur.com/p4Ibkee.png)

At this point, you should have an eclipse project with the following files:

![](http://i.imgur.com/Er9kSt9.png)

First, we're going to delete the Example commands and subsystems that eclipse created automatically.  Right click on ExampleCommand and ExampleSubsystem, and delete them.  That will cause a few errors in Robot.java and OI.java.

In Robot.java, remove the lines with errors that reference ExampleCommand and ExampleSubsyste.  Then press ctrl+shift+O to update your imports.  The file should look like this:

![](http://i.imgur.com/ORpm4Rv.png)

In OI.java, don't modify any code, but press ctrl-shift-O to automatically remove the broken import lines.

At this point save Robot.java and OI.java.  There should be no errors or warnings in the project.  You might want to try to compile and deploy to the robot to make sure things are working.

# Adding the motors in RobotMap.java
RobotMap.java is a file that consists entirely of numeric constants.  We use it to keep track of what hardware is plugged in to what place on the robot.  In future tutorials (TODO), you'll see how we can automatically generate wiring diagrams from this file.  For now, we just need to add two things, the left motor and the right motor.

Edit the RobotMap class to look like this (you can leave the comments in if you want.  I omit them for brevity).  I assume that the left motor is plugged into PWM #0 and the right is in PWM #1.  If not, change these values to match how the robot is wired.

    public class RobotMap {
        public static class Drive {
            public static final int LEFT_MOTOR = 0;
            public static final int RIGHT_MOTOR = 0;
        }
    }

If you're confused at me embedding one class within another, don't worry too much.  This is just an organizational trick, so we can group related things together.  Elsewhere in code, you can get these as `RobotMap.Drive.LEFT_MOTOR`, for example.

# Creating a subsystem
A subsystem is a group of related hardware.  As you get more experience making commands and subsystems, you'll see more specifically what they do.

To make a subsystem, right-click on the `org.usfirst.frc.team69.robot.subsystems` package, and select New -> Subsystem.

![](http://i.imgur.com/ETtcBLA.png)

In the drive subsystem, we are going to add two motors.  Here I assume each motor is controlled by a Talon.  If not, alter the code accordingly.  We add two `Talon` objects, which implement the `SpeedController` interface.  We also add an instance of a class called `RobotDrive`, which helps us control the two motors together as a drivetrain.

    public class DriveSubsystem extends Subsystem {
        private SpeedController leftMotor = new Talon(RobotMap.Drive.LEFT_MOTOR);
        private SpeedController rightMotor = new Talon(RobotMap.Drive.RIGHT_MOTOR);
        
        public RobotDrive drive = new RobotDrive(leftMotor, rightMotor);
        
        public void initDefaultCommand() {
            // TODO create a driving command and set it to default here
        }
    }

# Adding a driving command