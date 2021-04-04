# Main terminal block

|PIN | Usage            |SEC |
|----|------------------|----|
| -- | **Probes**       | -- |
|  1 | Probe pump       | 15 |
|  2 | Probe pump       | 16 |
|  3 | Probe boiler     | 17 |
|  4 | Probe boiler     | 18 |
|  5 | Probe jacuzzi    | 19 |
|  6 | Probe jacuzzi    | 20 |
|  7 | Probe freeze     | 21 |
|  8 | Probe freeze     | 22 |
|  9 | Probe swim       | 23 |
| 10 | Probe swim       | 24 |
| -- | **Thermostats**  | -- |
| 11 | Jacuzzi          | -- |
| 12 | Pump             | -- |
| 13 | Swim             | -- |
| 14 | Boiler           | -- |
| 15 | Freeze           | -- |
| -- | **LEDs**         | -- |
| 16 | Mode Auto        | -- |
| 17 | Start ON         | -- |
| 18 | Swim ON          | -- |
| 19 | Stop ON          | -- |
| 20 | Pump ON          | -- |
| 21 | Pump OFF         | -- |
| 22 | Fun ON           | -- |
| 23 | Fun OFF          | -- |
| 24 | Mode Auto ON     | -- |
| 25 | Heat             | -- |
| 26 | Swim             | -- |
| 27 | 38°C             | -- |
| 28 | Mode Auto OFF    | -- |
| 29 | Pellet Low       | -- |
| 30 | Filter Low       | -- |
| 31 | Over heat        | -- |
| 32 | Freeze           | -- |
| 33 | Boiler Alarm     | -- |
| -- | **Switches**     | -- |
| 34 | Mode Man         | -- |
| 35 | Mode Auto        | -- |
| 36 | Start            | -- |
| 37 | Swim             | -- |
| 38 | Stop             | -- |
| 39 | Pump Start       | -- |
| 40 | Pump Stop        | -- |
| 41 | Fun Start        | -- |
| 42 | Fun Stop         | -- |
| 43 | Sonoff +         | -- |
| 44 | Sonoff -         | -- |

# Raspi

|GPIO| Usage        | I/O | Pinout |
|----|--------------|-----|--------|
|  2 | SDA I2C | --- |  |
|  3 | SCL I2C | --- |  |
|  4 | Water meter | IN  | SP29.19|
|  5 | Pump on LED | IN  | 8c.4 |
|  6 | Fun LED | IN  | 8c.5 |
|  7 |  | OUT |  |
|  8 |  | OUT |  |
|  9 |  | OUT |  |
| 10 |  | OUT |  |
| 11 |  | OUT |  |
| 12 |  | OUT |  |
| 13 | Heat LED | IN  | 8c.6 |
| 14 |  | OUT |  |
| 15 |  | OUT |  |
| 16 |  | OUT |  |
| 17 | Man/auto LED | IN  | 8c.1 |
| 18 |  | OUT |  |
| 19 | Alarm LED | OUT | 8c.7 |
| 20 |  | OUT |  |
| 21 |  | OUT |  |
| 22 | Swim LED  | IN  | 8c.3 |
| 23 |  | OUT |  |
| 24 |  | OUT |  |
| 25 |  | OUT |  |
| 26 | Stop button | IN  | 8c.8 |
| 27 | Start LED | IN  | 8c.2 |

# 8 channels input module (8c)

|#|Command       |Pinout|GPIO|
|-|--------------|------|----|
|1|Man/auto LED  |16    | 17 |
|2|Start LED     |17    | 27 |
|3|Swim LED      |18    | 22 |
|4|Pump ON LED   |20    |  5 |
|5|Fun LED ?     |22    |  6 |
|6|Heat LED      |25    | 13 |
|7|Alarm LED     |33    | 19 |
|8|Stop button   |38    | 26 |

# 8 channels relays module (8r)

|#|Command       |Pinout|
|-|--------------|------|
|1|Stop          |36    |
|2|Swim ON       |--    |
|3|Swim OFF      |--    |
|4|Pump ON LED   |37    |
|5|Pump Start    |39    |
|6|Pump Stop     |40    |
|7|Fun Start     |41    |
|8|Fun Stop      |42    |
