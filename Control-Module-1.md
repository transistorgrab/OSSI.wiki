This section describes the Control Module 1, based on the KV30F ARM® Cortex-M4® microcontroller by NXP.

It's a small, two-layer, single-sided PCB (≈49.5 mm × 55 mm) containing the main controller of the inverter, a reference voltage source and a temperature sensor.

The module has 41 pins in a standard 2.54 mm (0.1 inch) pattern.

Requirements for the control module:
* 8 analog inputs, 12 bit resolution, preferably 2 separate ADC's on the microcontroller for simultaneous sampling of current and voltage 
* 2 reference voltage outputs (V<sub>ref</sub>, $\frac{1}{2}$ V<sub>ref</sub>): for single ended measurements and for AC measurements that require an offset
* filtered 3.3 V output for analog circuits
* 7 PWM outputs
* 2 digital outputs for LED control
* UART Tx and Rx
* I²C data and clock

## Module Pin Table

| Pin Number | Pin Name | Electrical Property | Description |
|:---:|----|-----|----|
 | 1 |+3V3_ANA        |Power output  | Provides 3.3 V analog power |
 | 2 |1V25_REF        |Power output  | Provides 1.25 V reference voltage|
 | 3 |2V50_REF        |Power output  | Provides 2.5 V reference voltage|
 | 4 |AGND            |Power output  | Analog ground. Do not connect on the board to digital ground!|
 | 5 |AC_grid_Vtg     |Input         | Analog input for AC grid voltage measurement. 3.3 V max!|
 | 6 |Relay_Ctrl_Vtg  |Input         | Analog input for AC voltage measurement between the grid relays. 3.3 V max!|
 | 7 |AGND            |Power output  | Analog ground. Do not connect on the board to digital ground!|
 | 8 |DC_Link_Vtg     |Input         | Analog input for DC link voltage measurement. 3.3 V max!|
 | 9 |AC_Current      |Input         | Analog input for AC current measurement. 3.3 V max!|
 |10 |AGND            |Power output  | Analog ground. Do not connect on the board to digital ground!|
 |11 |AC_Relay_Vtg    |Input         | Analog input for AC relay supply voltage. 3.3 V max!|
 |12 |DC_Input_Vtg    |Input         | Analog input for DC input voltage. 3.3 V max!|
 |13 |AGND            |Power output  | Analog ground. Do not connect on the board to digital ground!|
 |14 |DC_Current      |Input         | Analog input for DC current measurement. 3.3 V max!|
 |15 |AC_Inverter_Vtg |Input         | Analog input internal AC voltage measurement before the grid relays. 3.3 V max!|
 |16 |AGND            |Power output  | Analog ground. Do not connect on the board to digital ground!|
 |17 |LED_Ctrl_Red    |Output        | Digital output for controlling a LED. 3.3 V, 4 mA max!|
 |18 |LED_Ctrl_Green  |Output        | Digital output for controlling a LED. 3.3 V, 4 mA max!|
 |19 |GND             |Power input   | Digital ground. This is provided from the power supply of the main PCB.|
 |20 |+3V3            |Power input   | Power input for 3.3 V supply voltage.|
 |21 |GND             |Power input   | Digital ground. This is provided from the power supply of the main PCB.|
 |22 |UART_RX         |Input         | UART input. 3.3 V max! May be used as digital input|
 |23 |UART_TX         |Output        | UART output. 3.3 V, 4 mA max! May be used as digital output|
 |24 |GND             |Power input   | Digital ground. This is provided from the power supply of the main PCB.|
 |25 |I2C_Dat         |Bidirectional | I²C data line. 3.3 V, 4 mA max! On the module connected to a temperature sensor.|
 |26 |I2C_Clk         |Output        | I²C clock line. 3.3 V, 4 mA max! On the module connected to a temperature sensor.|
 |27 |GND             |Power input   | Digital ground. This is provided from the power supply of the main PCB.|
 |28 |PWM_Highside    |Output        | Digital output. Provides the PWM for driving the high side power supply. 3.3 V, 4 mA max!|
 |29 |Boost_T1        |Output        | Digital output. Provides the PWM for the DC booster circuit. 3.3 V, 4 mA max!|
 |30 |GND             |Power input   | Digital ground. This is provided from the power supply of the main PCB.|
 |31 |Relay_Vtg_Ctrl  |Output        | Digital output. Provides the PWM for controlling the grid relay supply voltage. 3.3 V, 4 mA max!|
 |32 |Bridge_T1       |Output        | Digital output. Provides the PWM for controlling V1 (high side 1) of the H4 inverter bridge. 3.3 V, 4 mA max!|
 |33 |GND             |Power input   | Digital ground. This is provided from the power supply of the main PCB.|
 |34 |Bridge_T2       |Output        | Digital output. Provides the PWM for controlling V2 (low side 1) of the H4 inverter bridge. 3.3 V, 4 mA max!|
 |35 |Bridge_T3       |Output        | Digital output. Provides the PWM for controlling V3 (high side 2) of the H4 inverter bridge. 3.3 V, 4 mA max!|
 |36 |GND             |Power input   | Digital ground. This is provided from the power supply of the main PCB.|
 |37 |Bridge_T4       |Output        | Digital output. Provides the PWM for controlling V4 (low side 2) of the H4 inverter bridge. 3.3 V, 4 mA max!|
 |38 |Inv_Relay_Ctrl  |Output        | Digital output. Switches the inverter-side grid relay. 3.3 V, 4 mA max!|
 |39 |GND             |Power input   | Digital ground. This is provided from the power supply of the main PCB.|
 |40 |Grid_Relay_Ctrl |Output        | Digital output. Switches the grid-side grid relay. 3.3 V, 4 mA max!|
 |41 |GND             |Power output  | Digital ground. This is provided from the power supply of the main PCB.|

## Controller Pin Assignment

|Pin|Signal/Description|
|:----:|----|
|1	| ❌ not connected |
|2	| ❌ not connected |
|3	| +3V3 supply voltage |
|4	| ⟂ Ground |
|5	| Analog input: DC link voltage |
|6	| ❌ not connected |
|7	| ⏚ Analog input: AC current |
|8	| ⏚ Analog input: AC relay voltage |
|9	| ⏚ Analog input: DC input voltage |
|10	| ❌ not connected |
|11	| Analog input: DC current |
|12	| ❌ not connected |
|13	| +3V3 analog supply voltage |
|14	| +2V5 reference voltage input |
|15	| Analog ground |
|16	| Analog ground |
|17	| Voltage reference ouput (optional) |
|18	| Analog input: AC inverter voltage |
|19	| ❌ not connected |
|20	| ❌ not connected |
|21	| ❌ not connected |
|22	| JTAG clock / serial programming interface SWDIO |
|23	| JTAG TDI / serial programming interface SWCLK |
|24	| JTAG TDO / serial programming interface Trace |
|25	| JTAG TMS |
|26	| Pullup to +3V3 (reserve) |
|27	| ❌ not connected |
|28	| ❌ not connected |
|29	| ❌ not connected |
|30	| +3V3 supply voltage |
|31	| ⟂ Ground |
|32	| 10 Mhz Oscillator input |
|33	| 10 Mhz Oscillator ouput |
|34	| Reset input |
|35	| UART RX for connection to communication module |
|36	| UART TX for connection to communication module |
|37	| ❌ not connected |
|38	| ❌ not connected |
|39	| PWM for highside supply for inverter bridge |
|40	| ❌ not connected |
|41	| Boost converter control (PWM) |
|42	| Relay voltage control (PWM) |
|43	| ❌ not connected |
|44	| Inverter control T1 (PWM) |
|45	| Inverter control T2 (PWM) |
|46	| Inverter control T3 (PWM) |
|47	| ⟂ Ground |
|48	| +3V3 supply voltage |
|49	| Inverter control T4 (PWM) |
|50	| ❌ not connected |
|51	| I²C clock (temperature sensor reading) |
|52	| I²C data  (temperature sensor reading) |
|53	| LED control (red) |
|54	| LED control (green) |
|55	| Inverter relay control |
|56	| Grid relay control |
|57	| Status LED 1 |
|58	| Status LED 2 |
|59	| ❌ not connected |
|60	| ❌ not connected |
|61	| ❌ not connected |
|62	| Analog input: AC grid voltage |
|63	| Analog input: Relay control voltage |
|64	| ❌ not connected |
