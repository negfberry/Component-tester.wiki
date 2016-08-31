Welcome to the MCT-1601 Component-tester wiki.

#Description#
## Supported devices ##
### Active devices: ###
* Displays pinout.
* Detects NPN and PNP bipolar transistors (BJTs), N-channel and P-channel metal oxide silicon field effect transistors (MOSFETs) (both enhancement and depletion mode), N-channel and P-channel junction field effect transistors (JFETs), insulated gate bipolar transistors (IGBTs), thyristors, triacs, and diodes.
* For BJTs, displays current gain (h<sub>FE</sub>), base-emitter voltage drop (V<sub>BE</sub>), and collector-emitter leakage current (I<sub>CEO</sub>).
* Identifies BJT Darlington pair transistors.
* For MOSFETs, displays the threshold voltage (V<sub>gs(th)</sub>), and the gate-source capacitance (C<sub>gs</sub>).
* For IGBTs, the gate voltage must be less than 5V. The tester displays the threshold voltage (V<sub>th</sub>), and the gate-emitter capacitance (C<sub>ge</sub>).
* For thyristors and triacs the latching and holding currents must be less than 6mA.
* For diodes, displays forward voltage drop (V<sub>F</sub>), low forward voltage drop (V<sub>F LOW</sub>), reverse leakage current (I<sub>R</sub>), and capacitance (C).
* LEDs are detected as diodes, with higher than normal V<sub>F</sub>.
* Detects double diodes (common anode, common cathode, series, and inverse-parallel). Displays forward voltage drop for the first diode (V<sub>F</sub>(a)), and forward voltage drop for the second diode (V<sub>F</sub>(b)).
* Zener diodes are detected, but only those with a Zener voltage less than 5V. Displays forward voltage drop (V<sub>F</sub>), Zener voltage (V<sub>Z</sub>), and and capacitance (C).

## Passive devices: ###
* Displays pinout.
* Detects and measures resistors, from 0Ω to 100MΩ.
* Detects and measures capacitors, from 25pF to 100mF.
* Detects and measures inductors, from 10µH to 20H.

## Features ##
* Push to test mode - press the test button to test the device under test (DUT).
* Continuous test mode - press  the continuous test button and the tester will repeat tests indefinitely. To stop testing, press and hold the continuous test button until a message is displayed telling you that the tester is leaving continuous mode.
* Calibration mode - press the calibration button. Calibration will proceed, and results and instructions for what you need to do will be displayed. Calibration data will be saved in non-volatile memory,
* The tester is protected from charged devices being connected by a relay that shorts the test connections until it is ready to test the DUT.
* Diagnostic are run on power up, to detect problems with the tester.

## Pictures of the PCB ##
![](https://github.com/negfberry/Component-tester/blob/master/MCT-1601-board-front.png)
![](https://github.com/negfberry/Component-tester/blob/master/MCT-1601-board-back.png)
