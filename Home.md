Welcome to the FRC3620_2019_Doug_TrainingRobot_VSCode wiki!

# Work Sessions

## At the start of the work session
* Make sure that git is set for the correct person.
* Make sure you are on the correct branch.
* Do a pull. 
## At the end of a work session
* Make sure that git is set for the correct person.
* Commit your work. Make sure that your name is on the commit.
* Push your work.  Make sure that your name is on the commit on the push.

# Writing new code


* If you need to add a subsystem:
    * make a copy of an existing subsystem and renaming it to your liking. You will need to fix the class name, the name of the contructor, and the file name (they all need to match). 
    * you will need to add the declaration for the new subsystem to Robot.java, and you will need to instantiate the new subsystem inside the robotInit() method in Robot.java.
* If you need to add a command, make a copy of the _EmptyCommand class and rename it to your liking. You will need to fix the class name, the name of the contructor, and the file name (they all need to match).

# Naming conventions:

* Class names start with capitals.
* Variables and method names start with lower case.
* Subsystems’ class name should end with “Subsystem”.
* Commands’ class name  should end with “Command”.
* Command names should be unambiguous (“MoveElevatorUpCommand” is better than “MoveUpCommand”).

# Code structure
* Put methods in your subsystems to access the hardware, and give them meaningful names (`runIntakeMotor`, `isBallInIntake`). Use those methods from your commands. If you are manipulating a WPIlib actuator or sensor from a command (`motorController.set`), something is wrong…
* When accessing CAN bus hardware from the methods in the subsystems, check to see if they are null before using them. They might not be present on a test board…

# Logging
* Do not just print out numbers to System.out. Finding the print statements later is difficult.
* We have good event logging. You don’t need to put System.out.printlns in. You can do log significant events and data in code, and turn the ones you want on and off relatively easily. See the section on logging.


# Logging

```
package org.usfirst.frc3620.FRC3620_Killer_Rabbit.commands;

import org.slf4j.Logger;
import org.usfirst.frc3620.logger.EventLogging;
import org.usfirst.frc3620.logger.EventLogging.Level;

import edu.wpi.first.wpilibj.command.Command;

/**
 *
 */
public class _EmptyCommand extends Command {
    
    Logger logger = EventLogging.getLogger(getClass(), Level.INFO);

    public _EmptyCommand() {
        // Use requires() here to declare subsystem dependencies
        // eg. requires(chassis);
    }

    // Called just before this Command runs the first time
    protected void initialize() {
        EventLogging.commandMessage(logger);
    }

    // Called repeatedly when this Command is scheduled to run
    protected void execute() {
        logger.debug("execute run");
    }

    // Make this return true when this Command no longer needs to run execute()
    protected boolean isFinished() {
        return false;
    }

    // Called once after isFinished returns true
    protected void end() {
        EventLogging.commandMessage(logger);
    }

    // Called when another command which requires one or more of the same
    // subsystems is scheduled to run
    protected void interrupted() {
        EventLogging.commandMessage(logger);
    }
}
```







