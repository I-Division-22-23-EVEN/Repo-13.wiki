# MOTOR SIZING

# Servo motor-1
Torque = F * r (In N-m) (SI UNIT) where F- Force acting on the body r- Lever arm length T- Torque

Volume of acrylic sheet=V= (2.7945 x 10-6 ) m3(IN SI UNIT)

Mass of acrylic sheet=m= (3.3254 x 10-3 ) kg (IN SI UNIT)

Total mass= (15x10-3) kg (IN SI UNIT)

g= acceleration due to gravity (9.81 m/s^2)

F=mg= 0.14715 N (AS PER NEWTON'S SECOND LAW OF MOTION)

Torque without FS, T=0.0284kg-cm

Factor of safety=1.5

Net torque, T= 0.0427 Kg- cm

Hence, we require a SG 90 Servo motor of 0.12 kg-cm torque


## Stepper motor-1
Torque = F * r (In N-m) (SI UNIT) where F- Force acting on the body r- Lever arm length T- Torque

Volume of acrylic sheet=V= (15.7945 x 10-6 ) m3(IN SI UNIT)

Mass of acrylic sheet=m= (30.359 x 10-3 ) kg (IN SI UNIT)

Total mass= (50x10-3) kg (IN SI UNIT)

g= acceleration due to gravity (9.81 m/s^2)

F=mg= 0.4905 N (AS PER NEWTON'S SECOND LAW OF MOTION)

Torque without FS, T=0.3kg-cm

Factor of safety=1.5

Net torque, T= 0.45 Kg- cm

Hence, we require 28byj-48 Stepper motor.


### BATTERY SIZING

Sl No | Component | Quantity | Operating Voltage | Operating Current of each Component | Total Current
-- | -- | -- | -- | -- | --
1 | Micro servo motor - SG 90 | 1 | 5V | 270mA | 270mA
2 | 28byj-48 Stepper MOTOR | 2 | 5V | 40mA | 80mA
3 | Arduino Mega 2560 | 1 | 5V | 100mA | 100mA
4 | LED | 2 | 3.5V | 20mA | 40mA
5 | IR Sensor | 1 | 5V | 43mA | 43mA
6 | HC-05 Bluetooth module | 1 | 3.3V | 50mA | 50mA

Total current consumption = 583mA

Factor of safety = 1.2.

Total current consumption(with factor of safety)= 699.6mA

Therefore we require an adapter of 5V, 1 A specification.

