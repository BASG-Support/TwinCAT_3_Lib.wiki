##M_Actuation
##Module: Actuation
***
###Summary
This function block (TwinCAT's equivalent of Class) wraps the MC2 function blocks into a convenient block with method and property calls.
This object is a module which means it is required to be running in the program at all times. 

Declaration:

`MachineAxis_01 : M_ACTUATION;`

During implementation:

`MachineAxis_01();`    
###Methods
* Halt
* Reset
* Home
* Home_Forced
* Move_Along
* Move_By
* Move_To
* Activate_External_SetPoint
* Deactivate_External_SetPoint
* Activate_TouchProbe
* Deactivate_TouchProbe

###Properties

***

* Acceleration
    * Get;
    * Set;
* Deceleration
    * Get;
    * Set;
* Jerk
    * Get;
    * Set;

***

* Enable
    * Get;
    * Set;
* Override
    * Get;
    * Set;

***

* Axis_Error
    * Get;
* Axis_Error_Id
    * Get;
* Hardware_Error_Code
    * Get;

* Set_Direction
    * Set;
* Set_Position
    * Set;
* Set_Velocity
    * Set;

* Calibrate_At_Limit
    * Get;
    * Set;
* Calibrate_To_Negative
    * Get;
    * Set;

* At_Negative_Limit
    * Get;
* At_Positive_Limit
    * Get;
* Disable_Limits
    * Get;
    * Set;
* Invert_Limits
    * Get;
    * Set;

* Has_Job
    * Get;
* Id
    * Get;
* Is_Moving
    * Get;
* Mode
    * Get;
    * Set;
* Position
    * Get;
* Velocity
    * Get;

* Jog_Backward
    * Set;
* Jog_Forward
    * Set;
* Jog_Velocity
    * Get;
    * Set;


