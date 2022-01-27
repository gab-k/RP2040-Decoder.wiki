Overview
--------------------------
![Block Diagram](https://github.com/1nct/RP2040-Decoder/blob/main/Block_Diagram.svg)

The above block diagram gives a general overview regarding the operation of components. For better illustration it has been divided into four functional blocks. Furthermore these functional blocks can be subdivided and will be explained in detail.

* Input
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
| Absolute max. auxillary output current<sup>(2)</sup>  | I<sub>AUX</sub>      |         | 750      | mA   |

(0): According to: [RP2040 Datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf) (assuming V<sub>DD</sub>  = 3.3V)

(1): According to: [BDR6133 Datasheet](https://datasheet.lcsc.com/lcsc/2101211904_Bardeen-Micro--BDR6133_C2687793.pdf)

(2): According to: [WNM2030 Datasheet](https://datasheet.lcsc.com/lcsc/1809191616_WILLSEMI-Will-Semicon-WNM2030-3-TR_C239769.pdf) (@25°C)
