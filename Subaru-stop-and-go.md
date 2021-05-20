Subaru stop and go adds automatic ACC resume when car in front starts moving.

## Electric parking brake models
If there is car in front, car is stopped and ACC is in Hold wait until distance to car in front starts increasing and then send gasPressed signal.

## Manual parking brake models
If there is car in front and car is stopped for more than 0.5 seconds then send Brake_Pedal Speed signal until distance to car in front  starts increasing.

## Signals

### Preglobal
- enabled
- CS.car_follow
- CS.out.standstill
- CS.close_distance
- Throttle Throttle_Pedal (EPB)

### Global
- enabled
- CS.car_follow
- CS.cruise_state
- CS.close_distance
- Throttle Throttle_Pedal (EPB)
- Brake_Pedal Speed (MPB)

## Supported models
- Outback 2015-2019
- Legacy 2015-2019
- Impreza 2017-2021
- Crosstrek 2017-2021
- Forester 2019-2021