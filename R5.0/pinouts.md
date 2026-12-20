# TeensyAmp R5.0 pinouts

## Teensy 4.1

![pinout](images/teensy41-R50-pinout.png)

| Teensy 4.1 pin | Teensy_Amp R5.0 |
| -------------: | :-------------- |
| Vin            | Vin +5V         |
| GND            | GND             |
| 3.3V           | IOVDD           |
| 18             | I2C SDA         |
| 19             | I2C SCL         |
| 17             | I2C SDA1        |
| 16             | I2C SCL1        |
| 3              | SHDNZO          |
| 21             | BCLK            |
| 20             | FSYNC           |
| 8              | SDOUT1          |
| 6              | SDOUT2          |
| 9              | SDOUT3          |
| 32             | SDOUT4          |
| 11             | LED1 (sync)     |
| 12             | LED2 (error)    |
| 14             | VIN2            |
| 25             | I2C SDA2        |
| 24             | I2C SCL2        |
| 30             | CRX3            |
| 31             | CTX3            |
| 28             | CAN SHDN        |
| 29             | CAN STB         |
| 26             | I/O OUT         |
| 27             | I/O IN          |


## TLV320ADC5140

Pins of the TLV320ADC5140 - see page 4 in the data sheet:

| pin | name        | connects to | Teensy 4.1 pins |
| --: | :---------- | :---------- | --------------: |
|  1  | AVDD        | 3.3V power supply. Connect 0.1-μF and 1-μF capacitors to GND and 3.3V supply. See Fig. 172. |    |
|  2  | AREG        | Analog on-chip regulator output voltage. Connect 0.1-μF and 10-μF capacitors to GND. |   |
|  3  | VREF        | Analog reference voltage filter output. Connect min. 1μF to AVSS |   |
|  4  | AVSS        | Analog ground. Short this pin directly to the board ground plane. All ground pins (AVSS and VSS) must be tied together. |   |
|  5  | MICBIAS     | To voltage divider for generating VGND, plus 1μF to GND |                 |
|  6  | IN1P_GPI1   | SIG1        |                 |
|  7  | IN1M_GPO1   | AREF        |                 |
|  8  | IN2P_GPI2   | SIG2        |                 |
|  9  | IN2M_GPO2   | AREF        |                 |
| 10  | IN3P_GPI3   | SIG3        |                 |
| 11  | IN3M_GPO3   | AREF        |                 |
| 12  | IN4P_GPI4   | SIG4        |                 |
| 13  | IN4M_GPO4   | AREF        |                 |
| 14  | SHDNZO      | Device hardware shutdown and reset (active low) | 3 |
| 15  | ADDR1_MISO  | I2C slave address A1 pin. Connect to GND/3.3V. |  |
| 16  | ADDR0_SCLK  | I2C slave address A0 pin. Connect to GND/3.3V. |  |
| 17  | SCL_MOSI    | clock pin for I2C control bus | 19 |
| 18  | SDA_SSZ     | data pin for I2C control bus | 18 |
| 19  | IOVDD       | Digital I/O 3.3V power supply. Connect 0.1-μF and 10-μF capacitors to GND. See Fig. 172. | Teensy 3.3V |
| 20  | GPIO1       | General purpose digital input/output 1 (e.g. MCLK) | unconnected |
| 21  | SDOUT       | Audio serial data bus output    |  8, 6, 9, 32 |
| 22  | BCLK        | Audio serial data bus bit clock | 21 |
| 23  | FSYNC       | Audio serial data bus frame synchronization signal (LRCLK) | 20 |
| 24  | DREG        | Digital regulator output voltage for digital core supply. Connect 0.1-μF and 10-μF capacitors to GND. |   |
|     | VSS         | Thermal pad is device ground. Short the thermal pad directly to the board ground plane. |   |

For layout instructions of the PCB see page 116 and Fig. 179 of the [TI TLV320ADC5140 data sheet](tlv320adc5140.pdf).


## EEPROM

[microchip 24CS128](24cs128.pdf) EEPROM with 128kbit.

| Teensy 4.1 pin  | 24CS218  |
| --------------: | :--------|
| 3.3V            |  VCC     |
| GND             |  VSS     |
| 25 SDA2         |  SDA     |
| 24 SCL2         |  SCL     |
| GND             |  A0      |
| GND             |  A1      |
| GND             |  A2      |
| GND             |  WP      |


## Real-time clock

[MAX31328](../R4.1/max31328.pdf) temperature compensated real-time clock.

| Teensy 4.1 pin  | MAX31328   |
| --------------: | :--------- |
| 3.3V            |  2 VCC     |
| GND             |  7 GND     |
| 19 SDA          |  9 SDA     |
| 18 SCL          | 10 SCL     |
| open            |  1 32kHz   |
| open            |  3 INT     |
| open or VCC?    |  4 RST     |
| GND             |  5 N.C.    |
| GND             |  6 N.C.    |
| -               |  8 VBAT    |


## CAN bus

[TI TCAN334 D](../R4.0/tcan334.pdf) CAN-FD transceiver.

[Littlefuse SP0503](sp05.pdf) to I/O IN and I/O OUT.

| Teensy 4.1 pin  | TCAN334 D  | SP0503 |
| --------------: | :--------- | :----- |
| 3.3V            |  3 VCC, connect 0.1-μF and 10-μF capacitors to GND. |
| GND             |  2 GND     | 1      |
| 30 CRX3         |  4 RXD     | -      |
| 31 CTX3         |  1 TXD     | -      |
| 28 CAN STB      |  8 STB     | -      |
| 29 CAN SHDN     |  5 SHDN    | -      |
| 26 I/O OUT      |  -         | 3      |
| 27 I/O IN       |  -         | 2      |
| -               |  -         | 4      |


## External sensors and devices

| Teensy 4.1 pin | Teensy_Amp R5.0 |
| -------------: | :-------------- |
| GND            | GND             |
| 3.3V           | VDD             |
| 24             | I2C2 SCL        |
| 25             | I2C2 SDA        |


## Status LEDs

| Teensy 4.1 pin | Teensy_Amp R5.0        |
| -------------: | :--------------------- |
| 11             | LED1 (sync, extern)    |
| 12             | LED2 (error, on board) |


