# Openpilot input signals

## Global platform
openpilot signal | formula | dbc signal |
-- | -- | -- |
gas | ["Throttle"]['Throttle_Pedal'] / 255. | `SG_ Throttle_Pedal : 32\|8@1+ (1,0) [0\|255] "" XXX` |
gasPressed | gas > 1e-5 |
brakePressed | ["Brake_Pedal"]['Brake_Pedal'] > 1e-5 |
brakeLights | ret.brakePressed
wheelSpeeds.fl | ["Wheel_Speeds"]['FL'] * CV.KPH_TO_MS |
wheelSpeeds.fr | ["Wheel_Speeds"]['FR'] * CV.KPH_TO_MS |
wheelSpeeds.rl | ["Wheel_Speeds"]['RL'] * CV.KPH_TO_MS |
wheelSpeeds.rr | ["Wheel_Speeds"]['RR'] * CV.KPH_TO_MS |
leftBlinker | ["Dashlights"]['LEFT_BLINKER'] |
rightBlinker | ["Dashlights"]['RIGHT_BLINKER'] |
leftBlindspot | ["BSD_RCTA"]['L_ADJACENT'] | 
leftBlindspot | ["BSD_RCTA"]['L_APPROACHING'] | 
rightBlindspot | ["BSD_RCTA"]['R_ADJACENT'] |
rightBlindspot | ["BSD_RCTA"]['R_APPROACHING'] |
can_gear | ["Transmission"]['Gear'] |
steeringAngle | ["Steering_Torque"]['Steering_Angle']
steeringTorque | ["Steering_Torque"]['Steer_Torque_Sensor']
steeringPressed | abs(ret.steeringTorque) > STEER_THRESHOLD[self.car_fingerprint] | 
cruiseState.enabled | ["CruiseControl"]['Cruise_Activated'] != 0 |
cruiseState.available | ["CruiseControl"]['Cruise_On'] != 0 |
cruiseState.speed | ["ES_DashStatus"]['Cruise_Set_Speed'] * CV.KPH_TO_MS |
self.Units | cp.vl["Dash_State"]['Units'] |
seatbeltUnlatched | cp.vl["Dashlights"]['SEATBELT_FL'] == 1 | 
doorOpen | ["BodyInfo"]['DOOR_OPEN_RR'] | 
doorOpen | ["BodyInfo"]['DOOR_OPEN_RL'] |
doorOpen | ["BodyInfo"]['DOOR_OPEN_FR'] |
doorOpen | ["BodyInfo"]['DOOR_OPEN_FL'] |
steerError | ["Steering_Torque"]['Steer_Error_1'] == 1 | 
steerWarning | ["Steering_Torque"]['Steer_Warning'] == 1 |
self.es_distance_msg | copy(["ES_Distance"]) |
self.es_lkas_msg | copy(["ES_LKAS_State"]) |

## Preglobal platform

openpilot signal | formula | dbc signal |
-- | -- | -- |
gas | ["Throttle"]['Throttle_Pedal'] / 255. | `SG_ Throttle_Pedal : 32\|8@1+ (1,0) [0\|255] "" XXX` |
gasPressed | gas > 1e-5 |
brakePressed | ["Brake_Pedal"]['Brake_Pedal'] > 1e-5 |
brakeLights | ret.brakePressed
wheelSpeeds.fl | ["Wheel_Speeds"]['FL'] * CV.KPH_TO_MS |
wheelSpeeds.fr | ["Wheel_Speeds"]['FR'] * CV.KPH_TO_MS |
wheelSpeeds.rl | ["Wheel_Speeds"]['RL'] * CV.KPH_TO_MS |
wheelSpeeds.rr | ["Wheel_Speeds"]['RR'] * CV.KPH_TO_MS |
leftBlinker | ["Dashlights"]['LEFT_BLINKER'] |
rightBlinker | ["Dashlights"]['RIGHT_BLINKER'] |
leftBlindspot | ["BSD_RCTA"]['L_ADJACENT'] | 
leftBlindspot | ["BSD_RCTA"]['L_APPROACHING'] | 
rightBlindspot | ["BSD_RCTA"]['R_ADJACENT'] |
rightBlindspot | ["BSD_RCTA"]['R_APPROACHING'] |
can_gear | ["Transmission"]['Gear'] |
steeringAngle | ["Steering_Torque"]['Steering_Angle']
steeringTorque | ["Steering_Torque"]['Steer_Torque_Sensor']
steeringPressed | abs(ret.steeringTorque) > STEER_THRESHOLD[self.car_fingerprint] | 
cruiseState.enabled | ["CruiseControl"]['Cruise_Activated'] != 0 |
cruiseState.available | ["CruiseControl"]['Cruise_On'] != 0 |
cruiseState.speed | ["ES_DashStatus"]['Cruise_Set_Speed'] * CV.KPH_TO_MS |
_speedUnits_ | cp.vl["Dash_State"]['Units'] |
seatbeltUnlatched | cp.vl["Dashlights"]['SEATBELT_FL'] == 1 |
doorOpen | ["BodyInfo"]['DOOR_OPEN_RR'] | 
doorOpen | ["BodyInfo"]['DOOR_OPEN_RL'] |
doorOpen | ["BodyInfo"]['DOOR_OPEN_FR'] |
doorOpen | ["BodyInfo"]['DOOR_OPEN_FL'] |
steerError | ["Steering_Torque"]["LKA_Lockout"] == 1 |
self.button | ["ES_CruiseThrottle"]["Button"] |
self.ready | not ["ES_DashStatus"]["Not_Ready_Startup"] | 
self.es_accel_msg | copy(["ES_CruiseThrottle"]) | 
