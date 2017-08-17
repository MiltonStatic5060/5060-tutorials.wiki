# DcMotor
Description:  
Code to represent a big silver tetrix motor on the robot.  

Variable Type:  `DcMotor`  
example usage:  

    DcMotor armMotor;

## Initialization Usage
The hardwareMap usage activates the motor and connects the real world device to your digital variable.  You must use this function for this and any device you ever use from the robot. Motors, Servos, Controllers, Modules, or Sensors.  
*required

    armMotor = hardwareMap.dcMotor.get("my_motorName");

The `.setMode()` function allows a person to use ENCODERS.  These things act as a counter for the motor and counts how far it has gone. There are multiple modes for encoders, but all require the encoder to be attached to the physical motor itself.  It can be described as a black thingy screwed on to the spinning part of the motor.  There exist motors with built-in encoders, but ours either have it attached or don't.  Useful for making robot move a certain distance.  We just don't have any encoders.

    armMotor.setMode(RUN_WITHOUT_ENCODERS);
    armMotor.setMode(RUN_USING_ENCODERS);

NEVER SET THE POWER OF THE MOTORS IN INIT.  THIS WILL MOVE THE MOTORS AND YOU CAN'T MOVE MOTORS DURING THIS STAGE IN THE COMPETITION THEY DISQUALIFY US.

    //armMotor.setPower(0); //Don't set power of motors in init!!!

## Loop Usage
Go ahead and set the power of the motors whenever you want to now, this is the official time for the robot to be able to move.

    armMotor.setPower(1); //or whatever. Must set to 0 to stop motor. If you leave it set to 1, and not change it after, it will stay 1.

That's pretty much it.  Here's official [DcMotor](https://miltonstatic5060.github.io/5060-tutorials/index.html) documentation

