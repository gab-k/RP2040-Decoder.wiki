Overview
--------------------------
![Block Diagram](https://github.com/1nct/RP2040-Decoder/blob/main/docs/svg/Block_Diagram.svg)

The above block diagram gives a general overview regarding the operation of components. For better illustration it has been divided into four functional blocks. Furthermore these functional blocks can be subdivided and will be explained below.

* Input Stage
  - DCC Signal Level Shift
  - Bridge Rectifier & Voltage Regulator
* Motor Driver
  - Motor Driver
  - Back EMF measurement (ADC)
* General Purpose
  - GPIO
  - Auxillary output
* Microcontroller
  - Flash memory
  - Crystal oscillator

Characteristics
--------------------------

| Parameter                                             | Symbol               | Minimum | Maximum  | Unit |
| ----------------------------------------------------- | --------------       | ------- | -------- | ---- |
| Absolute max. DCC Input Voltage                       | V<sub>DCC</sub>      | -25     | +25      | V    |
| Absolute max. GPIO Voltage<sup>(0)</sup>              | V<sub>PIN</sub>      | -0.5    | 3.3+0.5  | V    |
| Input Voltage High<sup>(0)</sup>                      | V<sub>IH</sub>       | 2.145   | 3.6      | V    |
| Input Voltage Low<sup>(0)</sup>                       | V<sub>IL</sub>       | 0       | 1.155    | V    |
| Total GPIO Current<sup>(0)</sup>                      | I<sub>IOVDD_MAX</sub>|         | 50       | mA   |
| Absolute max. motor output current<sup>(1)</sup>      | I<sub>MOTOR</sub>    |         | 2.8      | A    |
| Absolute max. auxillary output current<sup>(2)</sup>  | I<sub>AUX</sub>      |         | 400      | mA   |

(0): According to: [RP2040 Datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf) (assuming V<sub>DD</sub>  = 3.3V)

(1): According to: [BDR6133 Datasheet](https://datasheet.lcsc.com/lcsc/2101211904_Bardeen-Micro--BDR6133_C2687793.pdf)

(2): According to: [T2N7002BK Datasheet](https://datasheet.lcsc.com/lcsc/1810271831_TOSHIBA-T2N7002BK-LM_C146372.pdf)

Input Stage
--------------------------
![Input Stage](https://github.com/1nct/RP2040-Decoder/blob/main/docs/svg/Input_Stage.svg)

D1 Rectifies the DCC square-wave into +V, the amplitude is not critical as long as its within the 25V limit. The rectified voltage +V is then provided to the 3.3V voltage regulator (U1) and to the motor driver (U2).

The MOSFET on the right effectively translates the rather high DCC voltage to a suitable level for the microcontroller to process. When Q1 is turned off GPIO24 is pulled high by the RP2040, as soon as Q1 gets turned on (V<sub>GS</sub> > V<sub>GS,th</sub>), GPIO24 gets pulled to GND potential. R1 and R2 ensure that V<sub>GS</sub> doesnt exceed ±20V. 

Motor Driver
--------------------------
![Motor Driver](https://github.com/1nct/RP2040-Decoder/blob/main/docs/svg/Motor_Driver.svg)

The Motor Driver is a complete H-Bridge IC specifically made for DC-Motors.

In order to control the motor, it is necessary to measure the back-EMF. This is done by the ADC which measures at Points ADC_EMF_A and ADC_EMF_B respectively. The two resistors are used as a voltage divider.

Auxillary Output
--------------------------
![Auxillary Output](https://github.com/1nct/RP2040-Decoder/blob/main/docs/svg/Aux_Outputs.svg)

Switching of loads up to a maximum of about ~400mA can be done using four N-Channel MOSFETS. They are switching on the low-side which means the load effectively gets connected to GND potential as the Transistor starts to conduct.

GPIO
--------------------------
To Switch lighter loads, six GPIOs can be used. Alternatively they can of course be used as inputs as well (e.g. Reed switch).

Microcontroller
--------------------------
![Microcontroller](https://github.com/1nct/RP2040-Decoder/blob/main/docs/svg/Microcontroller.svg)

The Microcontroller needs a crystal oscillator to function properly. Flash memory is also needed as it holds the configuration variables and the program itself. R3 & C14 are used to filter ADC_AVDD (This might possibly be omitted in a future Revision).

Complete Schematic
--------------------------
![Auxillary Output](https://github.com/1nct/RP2040-Decoder/blob/main/docs/svg/RP2040-Decoder-Rev_0_2.svg)