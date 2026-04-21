# CAN bus signals for openpilot BYD ports

## BYD Sealion 7 (WIP)

### byd_sealion_7.dbc
openpilot signal | formula | dbc signal |
-- | -- | -- |
gas | ["DRIVE_STATE"]["RAW_THROTTLE"] | `SG_ RAW_THROTTLE : 30\|7@0+ (1,0) [0\|127] "" MCU` |
gasPressed | ["DRIVE_STATE"]["RAW_THROTTLE"] > 0 | `SG_ RAW_THROTTLE : 30\|7@0+ (1,0) [0\|127] "" MCU`
brakePressed | ["DRIVE_STATE"]["BRAKE_PRESSED"] | `SG_ BRAKE_PRESSED : 37\|1@0+ (1,0) [0\|1] "" MCU,ADAS_ECU`
brakeLights | N/A
wheelSpeeds.fl | ["WHEEL_SPEEDS"]["FL"] * CV.KPH_TO_MS | `SG_ FL : 0\|12@1+ (0.075,0) [0\|4095] "kph" MCU`
wheelSpeeds.fr | ["WHEEL_SPEEDS"]["FR"] * CV.KPH_TO_MS | `SG_ FR : 16\|12@1+ (0.075,0) [0\|4095] "kph" MCU`
wheelSpeeds.rl | ["WHEEL_SPEEDS"]["RL"] * CV.KPH_TO_MS | `SG_ RL : 28\|12@1+ (0.075,0) [0\|4095] "kph" MCU`
wheelSpeeds.rr | ["WHEEL_SPEEDS"]["RR"] * CV.KPH_TO_MS | `SG_ RR : 40\|12@1+ (0.075,0) [0\|4095] "" MCU`
leftBlinker | ["STALKS"]["LEFT_BLINKER"] | `SG_ LEFT_BLINKER : 37\|1@0+ (1,0) [0\|1] "" MCU`
rightBlinker | ["STALKS"]["RIGHT_BLINKER"] | `SG_ RIGHT_BLINKER : 38\|1@0+ (1,0) [0\|1] "" MCU`
leftBlindspot | N/A | N/A
leftBlindspot | N/A| N/A
rightBlindspot | N/A | N/A
rightBlindspot | N/A | N/A
gearShifter | ["DRIVE_STATE"]["GEAR"] | `SG_ GEAR : 40\|3@1+ (1,0) [0\|7] "" MCU`
steeringAngleDeg | ["STEER_MODULE_2"]["STEER_ANGLE_2"] | `SG_ STEER_ANGLE_2 : 0\|16@1- (0.1,0) [-3276.8\|3276.7] "deg" MCU,ADAS_ECU`
steeringTorque | ["STEERING_TORQUE"]["MAIN_TORQUE"] | `SG_ MAIN_TORQUE : 0\|16@1- (0.1,0) [-3276.8\|3276.7] "" MCU,ADAS_ECU`
steeringTorqueEPS | ["STEER_MODULE_2"]["DRIVER_EPS_TORQUE"] | `SG_ DRIVER_EPS_TORQUE : 16\|8@1+ (1,0) [0\|255] "" MCU,ADAS_ECU`
steeringPressed | self.update_steering_pressed(abs(ret.steeringTorqueEps) > CCP.STEER_DRIVER_OVERRIDE, 5) | 
cruiseState.enabled | ["ACC_HUD_ADAS"]["ACC_STATE"] in (3, 5) | `SG_ ACC_STATE : 19\|3@1+ (1,0) [0\|7] "" MCU`
cruiseState.available | ["ACC_HUD_ADAS"]["ACC_STATE"] in (2, 3, 5) | ` SG_ ACC_STATE : 19\|3@1+ (1,0) [0\|7] "" MCU`
cruiseState.speed | ["ACC_HUD_ADAS"]["SET_SPEED"] * CV.KPH_TO_MS | `SG_ SET_SPEED : 0\|8@1+ (0.5,0) [0\|127.5] "kph" MCU`
self.Units | N/A | N/A
seatbeltUnlatched | ["METER_CLUSTER"]["SEATBELT_DRIVER"]| `SG_ SEATBELT_DRIVER : 17\|1@0+ (1,0) [0\|1] "" MCU`
doorOpen | ["METER_CLUSTER"]["FRONT_RIGHT_DOOR"] | `SG_ FRONT_RIGHT_DOOR : 1\|1@1+ (1,0) [0\|1] "" MCU` 
doorOpen | ["METER_CLUSTER"]["FRONT_LEFT_DOOR"] | `SG_ FRONT_LEFT_DOOR : 3\|1@0+ (1,0) [0\|1] "" MCU`
doorOpen | ["METER_CLUSTER"]["BACK_LEFT_DOOR"] | `SG_ BACK_LEFT_DOOR : 5\|1@1+ (1,0) [0\|1] "" MCU`
doorOpen | ["METER_CLUSTER"]["BACK_RIGHT_DOOR"] | `SG_ BACK_RIGHT_DOOR : 7\|1@0+ (1,0) [0\|1] "" MCU`
steerError | N/A | N/A
steerWarning | N/A | N/A