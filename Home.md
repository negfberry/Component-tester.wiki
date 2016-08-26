Welcome to the MCT-1601 Component-tester wiki.

#Description#
## Supported devices ##
### Active devices: ###
* Displays pinout.
* Detects NPN and PNP bipolar transistors (BJTs), N-channel and P-Channel metal oxide silicon field effect transistors (MOSFETs) junction field effect transistors (JFETs), N-channel and P-channel insulated gate bipolar transistors (IGBTs), thyristors, triacs, and diodes.
* For BJTs, displays current gain (h<sub>FE</sub>), base-emitter voltage drop (V<sub>BE</sub>), and collector-emitter leakage current (I<sub>CEO</sub>).
* Identifies BJT Darlington pair transistors.
* For MOSFETs, displays the threshold voltage (V<sub>gs(th)</sub>), and the gate-source capacitance (C<sub>gs</sub>).
* For IGBTs, the gate voltage must be less than 5V. The tester displays the threshold voltage (V<sub>gs(th)</sub>), and the gate-emitter capacitance (C<sub>ge</sub>).
* For thyristors and triacs the latching and holding currents must be less than 6mA.
* For diodes, displays forward voltage drop (V<sub>F</sub>), low forward voltage drop (V<sub>F LOW</sub>), reverse leakage current (I<sub>R</sub>), and capacitance (C). 
* LEDs are detected as diodes, with higher than normal V<sub>F</sub>.
* Zener diodes are detected, but only as diodes (detection of Zeners < 5V is coming).

## Passive devices: ###
* Displays pinout.
* Detects and measures resistors, from 0Ω to 100MΩ.
* Detects and measures capacitors, from 25pF to 100mF.
* Detects and measures inductors, from 10µH to 20H.

## Features ##
* Push to test mode - press the test button to test the device under test (DUT).
* <nowiki>Continuous test mode - press and hold the test button for >= 1 seconds, and < 5 seconds and the tester will repeat tests indefinitely. To stop testing, press and hold the test button until a message is displayed telling you that it is leaving continuous mode.</nowiki>
* Calibration mode - press and hold the test button for >= 5 seconds. Calibration will proceed, and results and instructions for what you need to do will be displayed. Calibration data will be saved in non-volatile memory,
* The tester is protected from charged devices being connected by a relay that shorts the test connections until it is ready to test the DUT.
* Diagnostic are run on power up, to detect problems with the tester.

## Pictures of the PCB ##
![](https://github.com/negfberry/Component-tester/blob/master/MCT-1601-board-front.png)
![](https://github.com/negfberry/Component-tester/blob/master/MCT-1601-board-back.png)
