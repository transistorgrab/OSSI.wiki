This page lists the pin mapping for the main inverter controller. 

**Controller:** MKV30F64

**Last modified:** 2015-06-21

Pin No.|Function|functional<br />Group|Connected<br />Signal|I/O|Reset<br />value|post reset<br />initialisation|external<br /> <abbr title="Pull-Up">PU</abbr>/<abbr title="Pull-Down">PD</abbr>|Remarks
---|---|---|---|---|---|---|---|---
1||||||||
2||||||||
3|VDD|Power|+3V3|P||||
4|VSS|Power|DGND|P||||
5|ADC1_SE4a|Analog|DC_Link_Voltage|I||||
6|ADC1_SE5a|Analog|AC_Grid_Voltage|I||||AC voltage and current should be sampled simutanously
7|ADC0_SE6a|Analog|AC_Current|I||||AC voltage and current should be sampled simutanously
8|ADC0_SE7a|Analog|AC_Relay_Voltage|I||||
9|ADC0_DP0|Analog|DC_Voltage|I||||DC voltage and current should be sampled simutanously
10|ADC0_DM0|Analog||I||||
11|ADC1_DP0|Analog|DC_Current|I||||DC voltage and current should be sampled simutanously
12|ADC1_DM0|Analog||I||||
13|VDDA|Analog|+3V3_ANA|P||||
14|VREFH|Analog||P||||
15|VREFL|Analog|AGND|P||||
16|VSSA|Analog|AGND|P||||
17|VREF_OUT|Analog|+1V2_REF|O||||1.2 V Voltage reference output
18|ADC0_SE23|Analog|AC_Inverter_Voltage|I||||
19|CMP0_IN4|Analog||I||||
20||||||||
21||||||||
22|JTAG_TCLK|JTAG|JTAG_CLK|I||||
23|JTAG_TDI|JTAG|JTAG_TDI|I||||
24|JTAG_TDO|JTAG|JTAG_TDO|O||||
25|JTAG_TMS|JTAG|JTAG_TMS|||||
26|-|||||||
27|-|||||||
28|-|||||||
29|-|||||||
30|VDD|Power|+3V3|P||||
31|VSS|Power|DGND|P||||
32|EXTAL0|Clock||I||||
33|XTAL0|Clock||O||||
34|Reset|Reset||I|||PU|
35|UART0_RX|UART||I||||
36|UART0_TX|UART||O||||
37|UART0_RTS|UART||||||
38|UART0_CTS|UART||||||
39||||||||
40||||||||
41|FTM2_CH0|PWM||O||||Booster
42|FTM2_CH1|PWM||O||||Relay Voltage (+9V)
43||||||||
44|FTM0_CH0|PWM||O||||AC Bridge
45|FTM0_CH1|PWM||O||||AC Bridge
46|FTM0_CH2|PWM||O||||AC Bridge
47|VSS|Power|DGND|P||||
48|VDD|Power|+3V3|P||||
49|FTM0_CH3|PWM||O||||AC Bridge
50||||||||
51|I2C0_SCL|I2C|I2C_CLK|O||||Digital temperature sensor
52|I2C0_SDA|I2C|I2C_DAT|I/O||||Digital temperature sensor
53|PTC8|LED||O||||Output Fault LED (red)
54|PTC9|LED||O||||Output Operation LED (green)
55|PTC10|Relay||O||||Inverter facing relay
56|PTC11|Relay||O||||Grid facing relay
57||||||||
58||||||||
59||||||||
60||||||||
61||||||||
62||||||||
63|ADC0_SE7b|Analog|Relay Voltage (+9V)|I||||
64||||||||
