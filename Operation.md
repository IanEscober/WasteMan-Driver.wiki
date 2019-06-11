## Pin Connections and Default Values
### GarbageBin
#### MPU6050
- Pins - Interrupt = 2
```c
#define INTERRUPT_PIN 2
```
#### SIM808
- Pins - RX = 10, TX = 11
```c
SoftwareSerial SerialAT(10, 11);
```
#### HCSR04
- Pins - Trigger = 9, Echo = 7
```c
HCSR04 ultrasonic(9, 7, 33);
```
- Default detection height - 33 cm (change this values based on your setup) *Note: Always add a offset value of at least +1 to prevent detection malfunction. e.g. The example below have an actual height of 32 cm, +1 cm was added on the constructor and the comparison.
``` c
HCSR04 ultrasonic(9, 7, 33);
const float garbageBinHeight = 32.0;
if (prevLevel == 100 && level == 33) {...}
```
#### LED
- The LED lights up when all connections pass `Network > Internet > Broker` which signals the ability to device to send data. Otherwise it turns off if one of the connections is lost. However an automatic re-connection was implemented.
- Pins - 8
```c
#define LED_PIN 8
```

### Target Area Replica
#### SIM808
- Pins - RX = 10, TX = 11
```c
SoftwareSerial SerialAT(10, 11);
```
#### 74HC4051
- Pins - Select = [2,3,4], zOutput = 5, zInput = A0
```c
const int selectPins[3] = {2, 3, 4};
const int zOutput = 5;
const int zInput = A0;
```
#### LED
- The LED lights up when all connections pass `Network > Internet > Broker` which signals the ability to device to send data. Otherwise it turns off if one of the connections is lost. However an automatic re-connection was implemented.
- Pins - 9
```c
const int ledPin = 9;
```
