# MOTOR SIZING

|SI No| Object|	Quantity| Mass (in kg)|
|-----|-------|---------|-------------|
|01.|Container / BOX|1|0.100 x 1 = 0.100|
|02.|Hinge|2|0.279 x 2 = 0.558|
|03.|DC motor|2|0.165 x 2 = 0.330
|04.|Spur gear (large)|2|0.03 x 2 = 0.06
|05.|Spur gear (small)|1|0.018 x 1 = 0.018
|06.|Clamp|10|0.024 x 10 = 0.24
|07.|Servo motor|2|0.009 x 2 = 0.018

Total Mass of the Robot = 0.500 + 0.558 + 0.330 + 0.06 + 0.018 + 0.24 + 0.018 = 1.754 kg

FORCE

Force = 𝐹 = 𝑚𝑔 (𝑠𝑖𝑛𝜃 + 𝜇𝑐𝑜𝑠𝜃)

Where

m = Total mass of the load in Kg

g = Acceleration due to gravity

F = Force in N

For our project, 𝜃 = 30 & 𝜇 = 0.25

Therefore, F = 9.427 + 1.9249.8 (sin30+ 0.25cos30) = 1.924

Torque = T = F x d x FOS

where

F = Force

d = Perpendicular distance FOS = Factor of Safety

T = 1.924 X 2.5 X 1.5 = 7.215 kg-cm

For servo motors,

Mass of one door = 0.102 kg

Force on the motor = M x 9.8 = 1 N

Torque including FOS of 1.5 = 0.102 x 1.5 x 7 = 1.071 kg-cm

# BATTERY SIZING

|SI NO|COMPONENTS|QUANTITY|OPERATING VOLTAGE|OPERATING CURRENT|TOTAL CURRENT|
|-----|----------|--------|-----------------|-----------------|-------------|
|01.|DC Geared Motor|1|12V|300mA|300 x 1 = 300mA|
|02.|ESP 32|1|2.2V to 3.6V|150mA|150 x 1 = 150mA|
|03.|LED|2|3.6V|30mA|30 x 2 = 60mA|
|04.|Servo Motor|2|5V|650mA|650 x 2 = 1300mA|
|05.|IR Sensor|2|3.6V|20mA|20 x 2 = 40mA|
|06.|Buzzer|1|3V|20mA|20 x 1 = 20mA|

TABLE 
|     |For 12V|For 5V|
|-----|-------|------|
|Total Current|300mA|1500mA|
