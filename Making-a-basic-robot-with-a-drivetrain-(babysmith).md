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
            public static final int RIGHT_MOTOR = 1;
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

The last step is to actually add an instance of `DriveSubsystem` to the `Robot` class.  Modify `Robot` accordingly:

    public class Robot extends IterativeRobot {
        public static DriveSubsystem drivetrain;
        
        // ...

        public void robotInit() {
            drivetrain = new DriveSubsystem();

            // ...
        }

        // ...
    }

You might need to press ctrl-shift-O again to update your imports.

# Adding the joysticks
Before we can start driving, we need to have objects that represent the joysticks.  The place to do that is in the OI class.  We will assign the left joystick to port #0 and the right to port #1.  The numbering can be changed on the driver station.

    public class OI {
        public Joystick leftJoystick = new Joystick(0);
        public Joystick rightJoystick = new Joystick(1);
    }

In a later tutorial (TODO), you'll see how we can add buttons and assign them to commands.  You'll also see (TODO) how to automatically generate a map of the controls.

# Adding a driving command
Now that we have a drive subsystem, we need a command that will let us control it.  To create a command, right-click on the `org.frc.team69.robot.commands` package, and click New -> Command.  Name the command `UserTankDrive`.

All the actions that the robot can do are structured as commands.  A command is just a class with a few methods we can override to change how it behaves.  The lifecycle of a command is shown below.

![](https://i.imgur.com/pIngWat.png)

`initialize()` is for code that will run once before the command starts, and `interrupted()` and `end()` run before it finishes, depending on what caused it to finish.  For our driving command, we don't need to do anything in these methods, so we can leave them blank.

`execute()` is where the real work of the command happens.  This method is run repeatedly while the command is running.  This is where we want to set the drivetrain to move based on the position of the joysticks.

`isFinished()` tells the robot when the command is done.  We want this command to continue indefinitely, so `isFinished()` should always return `false`.

In addition, a command can require exclusive control of a subsystem.  This way, only one command runs on each subsystem at a time.  This is how we can manage running multiple commands on different parts of the robot at once.  Our driving command will require, guess what, the drive subsystem.  We put this information in the constructor for the command using the `requires()` method.

Putting it all together, the command should look as follows:

    public class UserTankDrive extends Command {

        public UserTankDrive() {
            requires(Robot.drivetrain);
        }
        
        protected void initialize() {
            // do nothing
        }

        protected void execute() {
            Robot.drivetrain.drive.tankDrive(Robot.oi.leftJoystick, Robot.oi.rightJoystick);
        }

        protected boolean isFinished() {
            return false;
        }

        protected void end() {
    	    // do nothing
        }

        protected void interrupted() {
    	    // do nothing
        }
    }

Now we have a working command.  The last thing to do is to make it run as the default command for the drive subsystem.  This means that when the drive subsystem isn't doing anything else, it will default to, well, driving.  Add the following to the `initDefaultCommand()` method in the drive subsystem:

    public void initDefaultCommand() {
        setDefaultCommand(new UserTankDrive());
    }

# Testing
At this point, the code should be able to compile cleanly and deploy to the robot.  **Make sure to put the robot on blocks before running it.**  Check that the speed controllers are plugged into PWM 0 and 1, and the joysticks are mapped to 0 and 1 in the driver station.

When you try driving the robot, if one or both of the sides turn backwards, then you likely need to invert it.  You can invert one of the sides by adding the following in the constructor for `DriveSubsystem`:

    public DriveSubsystem() {
        leftMotor.setInverted(true);  // if you need to invert the left
        rightMotor.setInverted(true); // if you need to invert the right
    }

If the left and right are switched, you may need to switch either the port numbers in RobotMap or the joystick numbers in OI.

If you've gotten this far, congratulations, you have a working drivetrain!

# Feedback
If anything in this tutorial doesn't work, you you found it hard to follow, please contact James or Yaseen so we can improve it.

# Further reading
* [Tutorial on QuickCommands](https://github.com/blucoat/reboot2015/wiki/Using-a-QuickCommand-to-simplify-commands)
* (TODO) tutorial on RobotInspector
* (TODO) tutorial on adding other subsystems and commands
* (TODO) wiki articles for reference on each of the topics mentioned