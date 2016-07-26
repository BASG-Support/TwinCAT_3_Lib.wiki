##M_Actuation
##Module: Actuation
***
###Summary
This function block (TwinCAT's equivalent of Class) wraps the MC2 function blocks into a convenient block with method and property calls.
This object is a module which means it is required to by running in the program at all times. 

Declaration:

`MachineAxis_01 : M_ACTUATION;`

During implementation:

`MachineAxis_01();`    
###Methods
* Enable
* Disable
* Reset
* Home
* MoveAlong
* MoveBy
* MoveTo
* Halt
* BeginJog
* EndJog
* BypassLimit
* ChangeLimitsType
* EnableLimits

###Properties
* Velocity
* Acceleration
* Deceleration
* Jerk
* <WIP>
