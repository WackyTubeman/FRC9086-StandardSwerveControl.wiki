# FRC9086-StandardSwerveControl

---

## Description
A standardized swerve module drive system for C++ created by FRC team 9086. This system should act as if it were plug and play. Input your motors and offsets, then use the drive methods, and you (should) have a working robot. Though every robot is different so expect some adjustment may be needed.

Current drive motor support:

 - REV Neo Brushless motor

---

## Usage

---

### DriveSystem.cpp

---
Note: Swerve module objects are public but adjusting those may mess up these methods


`DriveSystem::DriveSystem(int swerve1Drive, int swerve1Steer, double swerve1Offset, int swerve2Drive, int swerve2Steer, double swerve2Offset, int swerve3Drive, int swerve3Steer, double swerve3Offset, int swerve4Drive, int swerve4Steer, double swerve4Offset); `
>Creates a DriveSystem object with the parameters set 

- swerve 1 is front left
- swerve 2 is front right
- swerve 3 is back left
- swerve 4 is back right

(I know it looks scary, it is all just CAN IDs and offset angles)


`void DriveSystem::driveXbox(int id);`
>Takes an xbox controller id and drives with the inputs from it

`void DriveSystem::driveXboxGyro(int id);`
>Takes an xbox controller id and drives with the inputs from it for field oriented driving (WORK IN PROGRESS DO NOT USE)

`void DriveSystem::driveVectorOffset(double speed, double angle);`
>Takes a speed (-1, 1) and angle (in radians) to drive using the offset (will go in vector)

`void DriveSystem::driveVectorOffsetGyro(double speed, double angle);`
>Takes a speed (-1, 1) and angle (in radians) to drive using the offset with field oriented operation (will go in vector) (WORK IN PROGRESS DO NOT USE)

`void DriveSystem::driveVector(double speed, double angle);`
>Takes a speed (-1, 1) and angle (in radians) to drive each swerve in their own direction

`void DriveSystem::printDebuggingData();`
>Prints the swerve encoder locations to the frc smart dashboard for live debugging (ew bugs)

`void DriveSystem::setAngleOffset(int offset1, int offset2, int offset3, int offset4);`
>Sets the offset angles to whatever you specify

---

### SwerveModule.cpp

---
Note: This is used automatically by DriveSystem, but you can access the swerves directly or make them yourself

`SwerveModule::SwerveModule(int driveID, int steerID);`
>Creates an individual swerve module

`double SwerveModule::getPosition();`
>Returns the angle of the swerve module (in radians)

`void SwerveModule::setPosition(double position);`
>Sets the angle (in radians) of the swerve module

`void SwerveModule::setSpeed(double speed);`
>Sets the speed (-1, 1) of the swerve module

`void SwerveModule::setState(double speed, double position);`
>Sets the speed (-1, 1) and angle (radians) of the swerve module

`void SwerveModule::setDriveCoast(bool coast);`
>Sets the drive motor to coast (true) or brake (false/default)

---
## Contact Information
* Website: [frc9086.com](frc9086.com)
* Email: [wildcatrobotics9086@gmail.com](WildcatRobotics9086@gmail.com)