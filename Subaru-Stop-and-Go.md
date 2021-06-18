Openpilot Subaru Stop and Go feature enables automatic ACC resume when car in front starts moving. Engaging ACC while car is stopped and there is no lead car is disabled.

## Electric parking brake models
If there is car in front, car is stopped and ACC is in Hold, wait until distance to car in front starts increasing and then send Throttle Throttle_Pedal signal to Eyesight to resume ACC.

## Manual parking brake models
If there is car in front and car is stopped for more than 0.5 seconds (before first ACC state transition) then send Brake_Pedal Speed signal to Eyesight (to avoid ACC disengage) until distance to car in front starts increasing. 

Note: Manual parking brake method currently works only for supported Global Platform models and is experimental (needs more testing).

## Github
Test branches
- https://github.com/martinl/panda/tree/subaru-sng-test
- https://github.com/martinl/openpilot/tree/subaru-sng-test

## TODO
- find car_follow signal for preglobal Forester and WRX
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
- Ascent 2019-2020
- Outback 2015-2019
- Legacy 2015-2019
- Impreza 2017-2019
- Crosstrek 2018-2019
- Forester 2019-2021

## Not supported models
- Forester 2017-2018 - missing car_follow signal in dbc
- WRX 2018 - missing car_follow signal in dbc
- Crosstrek Hybrid 2020 - Throttle_Hybrid message is on can1, Throttle message on can0 is not used
- Outback 2020 - Throttle message is on both can0 and can1, does not react to message sent only on can0