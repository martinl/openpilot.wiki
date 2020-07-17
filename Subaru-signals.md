# Openpilot input signals

## Global platform
### subaru_global_2017.dbc

openpilot signal | formula | dbc signal |
-- | -- | -- |
gas | ["Throttle"]['Throttle_Pedal'] / 255. | `SG_ Throttle_Pedal : 32\|8@1+ (1,0) [0\|255] "" XXX` |
gasPressed | gas > 1e-5 |
brakePressed | ["Brake_Pedal"]['Brake_Pedal'] > 1e-5 | `SG_ Brake_Pedal : 36\|12@1+ (1,0) [0\|65535] "" XXX`
brakeLights | ret.brakePressed
wheelSpeeds.fl | ["Wheel_Speeds"]['FL'] * CV.KPH_TO_MS | `SG_ FL : 51\|13@1+ (0.057,0) [0\|255] "kph" XXX`
wheelSpeeds.fr | ["Wheel_Speeds"]['FR'] * CV.KPH_TO_MS | `SG_ FR : 12\|13@1+ (0.057,0) [0\|255] "kph" XXX`
wheelSpeeds.rl | ["Wheel_Speeds"]['RL'] * CV.KPH_TO_MS | `SG_ RL : 38\|13@1+ (0.057,0) [0\|255] "kph" XXX`
wheelSpeeds.rr | ["Wheel_Speeds"]['RR'] * CV.KPH_TO_MS | `SG_ RR : 25\|13@1+ (0.057,0) [0\|255] "kph" XXX`
leftBlinker | ["Dashlights"]['LEFT_BLINKER'] | `SG_ LEFT_BLINKER : 50\|1@1+ (1,0) [0\|3] "" XXX`
rightBlinker | ["Dashlights"]['RIGHT_BLINKER'] | `SG_ RIGHT_BLINKER : 51\|1@1+ (1,0) [0\|1] "" XXX`
leftBlindspot | ["BSD_RCTA"]['L_ADJACENT'] == 1 | `SG_ L_ADJACENT : 49\|1@1+ (1,0) [0\|1] "" XXX`
leftBlindspot | ["BSD_RCTA"]['L_APPROACHING'] == 1| `SG_ L_APPROACHING : 59\|1@1+ (1,0) [0\|1] "" XXX`
rightBlindspot | ["BSD_RCTA"]['R_ADJACENT'] == 1 | `SG_ R_ADJACENT : 48\|1@1+ (1,0) [0\|1] "" XXX`
rightBlindspot | ["BSD_RCTA"]['R_APPROACHING'] == 1 | `SG_ R_APPROACHING : 58\|1@1+ (1,0) [0\|1] "" XXX`
can_gear | ["Transmission"]['Gear'] | `SG_ Gear : 24\|8@1+ (1,0) [0\|255] "" XXX`
steeringAngle | ["Steering_Torque"]['Steering_Angle'] | `SG_ Steering_Angle : 32\|16@1- (-0.0217,0) [0\|255] "" X`
steeringTorque | ["Steering_Torque"]['Steer_Torque_Sensor'] | `SG_ Steer_Torque_Sensor : 16\|11@1- (-1,0) [0\|3] "" XXX`
steeringPressed | abs(ret.steeringTorque) > STEER_THRESHOLD[self.car_fingerprint] | 
cruiseState.enabled | ["CruiseControl"]['Cruise_Activated'] != 0 | `SG_ Cruise_Activated : 41\|1@1+ (1,0) [0\|3] "" XXX`
cruiseState.available | ["CruiseControl"]['Cruise_On'] != 0 | `SG_ Cruise_On : 40\|1@1+ (1,0) [0\|3] "" XXX`
cruiseState.speed | ["ES_DashStatus"]['Cruise_Set_Speed'] * CV.KPH_TO_MS | `SG_ Cruise_Set_Speed : 40\|8@1+ (1,0) [0\|255] "" XXX`
self.Units | ["Dash_State"]['Units'] | `SG_ Units : 29\|3@1+ (1,0) [0\|7] "" XXX`
seatbeltUnlatched | ["Dashlights"]['SEATBELT_FL'] == 1 | `SG_ SEATBELT_FL : 48\|1@1+ (1,0) [0\|1] "" XXX`
doorOpen | ["BodyInfo"]['DOOR_OPEN_RR'] | `SG_ DOOR_OPEN_RR : 35\|1@1+ (1,0) [0\|1] "" XXX` 
doorOpen | ["BodyInfo"]['DOOR_OPEN_RL'] | `SG_ DOOR_OPEN_RL : 34\|1@1+ (1,0) [0\|1] "" XXX`
doorOpen | ["BodyInfo"]['DOOR_OPEN_FR'] | `SG_ DOOR_OPEN_FR : 33\|1@1+ (1,0) [0\|3] "" XXX`
doorOpen | ["BodyInfo"]['DOOR_OPEN_FL'] | `SG_ DOOR_OPEN_FL : 32\|1@1+ (1,0) [0\|255] "" XXX`
steerError | ["Steering_Torque"]['Steer_Error_1'] == 1 | `SG_ Steer_Error_1 : 12\|1@0+ (1,0) [0\|1] "" XXX`
steerWarning | ["Steering_Torque"]['Steer_Warning'] == 1 | `SG_ Steer_Warning : 29\|1@1+ (1,0) [0\|1] "" XXX`
self.es_distance_msg | copy(["ES_Distance"]) | `BO_ 545 ES_Distance: 8 XXX`
self.es_lkas_msg | copy(["ES_LKAS_State"]) | `BO_ 802 ES_LKAS_State: 8 XXX`

## Preglobal platform
### subaru_outback_2015.dbc

openpilot signal | formula | dbc signal |
-- | -- | -- |
gas | ["Throttle"]['Throttle_Pedal'] / 255. | `SG_ Throttle_Pedal : 0\|8@1+ (0.392157,0) [0\|255] "" XXX`
gasPressed | gas > 1e-5 |
brakePressed | ["Brake_Pedal"]['Brake_Pedal'] > 1e-5 | `SG_ Brake_Pedal : 16\|8@1+ (1,0) [0\|255] "" XXX`
brakeLights | ret.brakePressed
wheelSpeeds.fl | ["Wheel_Speeds"]['FL'] * CV.KPH_TO_MS | `SG_ FL : 0\|16@1+ (0.0592,0) [0\|255] "KPH" XXX`
wheelSpeeds.fr | ["Wheel_Speeds"]['FR'] * CV.KPH_TO_MS | `SG_ FR : 16\|16@1+ (0.0592,0) [0\|255] "KPH" XXX`
wheelSpeeds.rl | ["Wheel_Speeds"]['RL'] * CV.KPH_TO_MS | `SG_ RL : 32\|16@1+ (0.0592,0) [0\|255] "KPH" XXX`
wheelSpeeds.rr | ["Wheel_Speeds"]['RR'] * CV.KPH_TO_MS | `SG_ RR : 48\|16@1+ (0.0592,0) [0\|255] "KPH" XXX`
leftBlinker | ["Dashlights"]['LEFT_BLINKER'] | `SG_ LEFT_BLINKER : 44\|1@1+ (1,0) [0\|1] "" XXX`
rightBlinker | ["Dashlights"]['RIGHT_BLINKER'] | `SG_ RIGHT_BLINKER : 45\|1@1+ (1,0) [0\|1] "" XXX`
leftBlindspot | ["BSD_RCTA"]['L_ADJACENT'] | `SG_ L_ADJACENT : 33\|1@1+ (1,0) [0\|1] "" XXX`
leftBlindspot | ["BSD_RCTA"]['L_APPROACHING'] | `SG_ L_APPROACHING : 43\|1@1+ (1,0) [0\|1] "" XXX`
rightBlindspot | ["BSD_RCTA"]['R_ADJACENT'] | `SG_ R_ADJACENT : 32\|1@1+ (1,0) [0\|1] "" XXX`
rightBlindspot | ["BSD_RCTA"]['R_APPROACHING'] | `SG_ R_APPROACHING : 42\|1@1+ (1,0) [0\|1] "" XXX`
can_gear | ["Transmission"]['Gear'] | `SG_ Gear : 48\|4@1+ (1,0) [0\|15] "" XXX`
steeringAngle | ["Steering_Torque"]['Steering_Angle'] | `SG_ Steering_Angle : 40\|16@1- (-0.033,0) [-600\|600] "" XXX`
steeringTorque | ["Steering_Torque"]['Steer_Torque_Sensor'] | `SG_ Steer_Torque_Sensor : 29\|11@1- (1,0) [-1000\|1000] "" XXX`
steeringPressed | abs(ret.steeringTorque) > STEER_THRESHOLD[self.car_fingerprint] | 
cruiseState.enabled | ["CruiseControl"]['Cruise_Activated'] != 0 | `SG_ Cruise_Activated : 49\|1@1+ (1,0) [0\|1] "" XXX`
cruiseState.available | ["CruiseControl"]['Cruise_On'] != 0 | `SG_ Cruise_On : 48\|1@1+ (1,0) [0\|1] "" XXX`
cruiseState.speed | ["ES_DashStatus"]['Cruise_Set_Speed'] * CV.KPH_TO_MS | `SG_ Cruise_Set_Speed : 24\|8@1+ (1,0) [0\|255] "" XXX`
_speedUnits_ | ["Dash_State"]['Units'] | `SG_ Units : 15\|1@1+ (1,0) [0\|1] "" XXX`
seatbeltUnlatched | ["Dashlights"]['SEATBELT_FL'] == 1 | `SG_ SEATBELT_FL : 40\|1@1+ (1,0) [0\|1] "" XXX`
doorOpen | ["BodyInfo"]['DOOR_OPEN_RR'] | `SG_ DOOR_OPEN_RR : 27\|1@1+ (1,0) [0\|1] "" XXX`
doorOpen | ["BodyInfo"]['DOOR_OPEN_RL'] | `SG_ DOOR_OPEN_RL : 26\|1@1+ (1,0) [0\|1] "" XXX`
doorOpen | ["BodyInfo"]['DOOR_OPEN_FR'] | `SG_ DOOR_OPEN_FR : 24\|1@1+ (1,0) [0\|1] "" XXX`
doorOpen | ["BodyInfo"]['DOOR_OPEN_FL'] | `SG_ DOOR_OPEN_FL : 25\|1@1+ (1,0) [0\|1] "" XXX`
steerError | ["Steering_Torque"]["LKA_Lockout"] == 1 | `SG_ LKA_Lockout : 27\|1@1+ (1,0) [0\|1] "" XXX`
self.button | ["ES_CruiseThrottle"]["Button"] | `SG_ Button : 48\|3@1+ (1,0) [0\|7] "" XXX`
self.ready | not ["ES_DashStatus"]["Not_Ready_Startup"] | `SG_ Not_Ready_Startup : 0\|3@1+ (1,0) [0\|7] "" XXX`
self.es_accel_msg | copy(["ES_CruiseThrottle"]) | `BO_ 353 ES_CruiseThrottle: 8 XXX`
