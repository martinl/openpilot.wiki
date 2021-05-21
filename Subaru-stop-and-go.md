Subaru stop and go adds automatic ACC resume when car in front starts moving.

## Electric parking brake models
If there is car in front, car is stopped and ACC is in Hold, wait until distance to car in front starts increasing and then send gasPressed signal to get out of ACC Hold state.

## Manual parking brake models
If there is car in front and car is stopped for more than 0.5 seconds then send Brake_Pedal Speed signal (to avoid ACC disengage) until distance to car in front starts increasing.

## TODO
- find car_follow message/signal for preglobal Forester and WRX
- automatic EPB/MPB detection, currently requires toggle in openpilot menu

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

## Not supported models
- Forester 2017-2018 - missing car_follow signal in dbc
- WRX - missing car_follow signal in dbc
- Crosstrek Hybrid 2020 - Hybrid_Throttle message is on can1
- Outback 2020 - Throttle message is on both can0 and can1, does not react to message sent only on can0