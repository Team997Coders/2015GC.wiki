# Wiring

## DIO

    | # | Sensor |
    | 0 | DriveTrain RightDriveEncoder |
    | 1 | DriveTrain RightDriveEncoder |
    | 2 | Elevator ElevatorTopLimit |
    | 3 | Elevator ElevatorEncoder |
    | 4 | Elevator ElevatorEncoder |
    | 5 | DriveTrain LeftDriveEncoder |
    | 6 | DriveTrain LeftDriveEncoder |
    | 7 | Elevator ElevatorBottomLimit |

## PWMs

    | # | Motor | Type |
    | 0 | Gatherer GatherLeft | Talon |
    | 1 | Gatherer GatherRight | Talon |
    | 2 | DriveTrain RightSpeedController | VictorSP |
    | 3 | DriveTrain LeftSpeedController | VictorSP |
    | 4 | Elevator ElevatorSpeedController | Talon |

## Analog Inputs

    | # | Sensor |
    | 1 | DriveTrain DriveGyro |

## PCM 0

    | # | Solenoid |
    | 0 | DriveTrain DriveShiftSolenoid Forward |
    | 1 | DriveTrain DriveShiftSolenoid Reverse |
    | 2 | Elevator ElevatorBrakeSolenoid Forward |
    | 3 | Elevator ElevatorBrakeSolenoid Reverse |
    | 4 | Gatherer GatherSolenoid Forward |
    | 5 | Gatherer GatherSolenoid Reverse |
    | 6 | BinGrabber BinSolenoid Forward |
    | 7 | BinGrabber BinSolenoid Reverse |