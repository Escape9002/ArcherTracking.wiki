Here you can find Info about the last releases of the BLETest-App and what they could do! <br/>
**Be carefull, releases under komV4 are not working with the recent librarie of the MPU9250!**

## komV1
### Arduino

The MPU9250 is read and debugged. BLE-Code is written (not sure wether it works or not).

* Sending: nothing (possible BLE)
* Accels: full Gyroskope, full Magnetometer, full Accelration
* Type: not sending

**ANDROID**
* BLE-Connectivity (Scan, Connect, Disconnect, Receive Data)
* **Receiving: ** short
* **Output:** Text



## komV2
### Arduino

The Acceleration of one side of the MPU9250 is taken and send as a [short](https://www.arduino.cc/reference/en/language/variables/data-types/short/) to the phone. 

* Sending: BLE
* Accels: Acceleration of one side
* Type --> [short](https://www.arduino.cc/reference/en/language/variables/data-types/short/)

**ANDROID**
* BLE-Connectivity (Scan, Connect, Disconnect, Receive Data)
* **Receiving:** Short
* **Output:** Text

## komV3
### Arduino

The Acceleration is converted into a String and send via BLE to the phone. The Data is written as pure Text.

* Sending: BLE
* Accels: x,y,z-Aceleration
* Type --> [String](https://www.arduino.cc/reference/de/language/variables/data-types/stringobject/): "S/xA/yA/zA/E"

**ANDROID**
* BLE-Connectivity (Scan, Connect, Disconnect, Receive Data)
* **Receiving:** String
* **Output:** Text, Graph, Animation, Analyse Chart, Debugging, Read Data

**Own Outputs:** 
1. Analyse Chart: After each shot the older graphs are put into one Graph (mulitple Lines, one coordinate system)
2. Read Data: Data is read from storage
 

## komV4
### Arduino

The Velocity from the MPU9250 is converted into a String and send via BLE to the phone. Data is written as a CSV.

* Sending: BLE
* Accels: x,y,z-Aceleration
* Type --> [String](https://www.arduino.cc/reference/de/language/variables/data-types/stringobject/): "xA,yA,zA"

**ANDROID**
* BLE-Connectivity (Scan, Connect, Disconnect, Receive Data)
* **Receiving:** String
* **Output:** Text, Graph, Animation, Analyse Chart, Debugging, Read Data

**Own Outputs:** 
1. Analyse Chart: After each shot the older graphs are put into one Graph (mulitple Lines, one coordinate system)
2. Read Data: Data is read from storage

## komV5 (not released)
### Arduino

The MPU9250 is read and debugged. BLE-Code is written and offers 2 characteristics. `Wire.h` is configured to support the 400kHz of the MPU9250, the possibilities of a low pass filter are to be looked at.

* Sending: BLE [2 Characteristics (Accel and Gyro)]
* Accels: Gyroskope, Accelration [x,y,z]
* Type --> [String](https://www.arduino.cc/reference/de/language/variables/data-types/stringobject/): accl: `xA,yA,zA`  gyro: `xG,yG,zG`
 

**ANDROID**
* BLE-Connectivity (Scan, Connect, Disconnect, Receive Data)
* **Receiving: ** String
* **Output:** Text, Graph, Animation, Analyse Chart, Debugging, Read Data