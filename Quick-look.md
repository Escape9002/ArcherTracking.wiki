# Welcome to the ArcherTracker!
![The 3D-printed Box](https://github.com/Escape9002/ArcherTracking/blob/main/Documentation/V1-7/HardwareVisual/IMG_9973%20(4).JPG)
## What does it aim to do?

The Archer is tracked via MotionSensors. This allows an App to analyse the way the archer shoots. After a bit of Training the App, the Archer is meant to see his mistakes directly on the App and maybe even receiving tipps. 
The finished programm is meant to help when training alone without a Teacher or partner looking out for mistakes.

## What was used?
Please take a look at the [Documentation](https://github.com/Escape9002/ArcherTracking/blob/main/Documentation/V1-7/ProjectDocu/Schriftliche%20Arbeit.pdf).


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
 

## komV4 (not released)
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
