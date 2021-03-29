# Main terminal block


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