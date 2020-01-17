# Built-in Drivetrain SubSystems
HAL contains a pre-built subsystems for common drivetrains. Supported drivetrains are Mecanum Drive, Omni Wheel Drive, Tank Drive, and Quad Wheel Drive. 
## Using the Built-In Drivetrains Without the Config System
Each drivetrain contains its own Params object used to configure its settings. MecanumDrive, for example, contains a MecanumDrive.Params object. This object is passed to the subsystem after the robot parameter. Each Params object requires the hardwaremap configuration names of all necessary motors (this is part of the Params constructor). Each function in the Params object returns the params object itself, which makes it possible to set settings in a chain. For example: `new TankDrive.Params("leftMotor", "rightMotor").setSetting1(1).setSetting2(2);`
## Using the Built-In Drivetrains with the Partial Config System
Each drivetrain can also use a "SpecificParams" object, that takes the same arguments as Params. By using SpecificParams, however, all non-numerical settings will be set using the config system. All numerical settings, however, will still be set using the same type of setting chain system as in Params.
## Using the Built-In Drivetrains with the Config System
If only the motor configuration names are passed to the subsystem (i.e., no Params object is used in the constructor), then every setting in the drivetrain will be configurable via the config system.
## Common Drivetrain Settings
### DriveType
This specifies the type of driver control system the robot uses. There are 5 different possible drive types, S
# PID Controller

# VisionSubSystem

# Customizable Gamepad

# Robot functions

# Wait Commands

# Toggle

# ArrayMath and Vector

# EncoderToDistanceProcessor