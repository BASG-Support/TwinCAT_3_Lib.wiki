#Properties

###Dynamics

Acceleration : LREAL
* Get;
* Set;

Deceleration : LREAL
* Get;
* Set;

Jerk : LREAL
* Get;
* Set;

***

###Energise

Enable : BOOL
* Get;
* Set;

Override : LREAL
* Get;
* Set;

***

###Error

Axis_Error
* Get;
Axis_Error_Id
* Get;
Hardware_Error_Code
* Get;

***

###External Set Point

Set_Direction
* Set;
Set_Position
* Set;
Set_Velocity
* Set;

***

###Homing Configuration

Calibrate_At_Limit
* Get;
* Set;

Calibrate_To_Negative
* Get;
* Set;

***

###Limits

At_Negative_Limit
* Get;

At_Positive_Limit
* Get;

Disable_Limits
* Get;
* Set;

Invert_Limits
* Get;
* Set;

***

###Info

Has_Job
* Get;

Id
* Get;

Is_Moving
* Get;

Mode
* Get;
* Set;

Position
* Get;

Velocity
* Get;

***

###Manual Motion

Jog_Backward
* Set;

Jog_Forward
* Set;

Jog_Velocity
* Get;
* Set;