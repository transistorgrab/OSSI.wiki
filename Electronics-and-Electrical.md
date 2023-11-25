The requirements for the electronics and electrical designs are to be found here: [[Hardware Requirements]].
For the implementation of the schematics and PCB layout there are several [[Design Rules]] to be followed.

For a first implementation it may be useful to focus on a "micro inverter", meaning an inverter that is only supplied by a single solar panel with a maximum output power of 300 W.

Even for this smaller device all the necessary building blocks for a bigger device are needed. 
So in a further development step "only" the power electronics and control software parameters need to be modified. 

During the "Covid years" the supply situation for controllers got pretty bad.
Therefore, the decision was made to place the inverter controller on it's own PCB named OSSI-CM1 ([[Control Module 1]]). This opens the possibility to switch controllers but keep the general layout untouched.
For the description of the control module head over to section [[Control Module 1]].

Table of contents:

[TOC]

# Controller design

The design will be based on a Freescale MKV30F64 (MKV30F64VLH10) controller.
The decision matrix for the chosen controller is documented here: [[Controller Decision Matrix]].

The actual pin assignment of the controller is documented in the [[Pin Assignment List]].

Main features of the chosen controller:

- ARM Cortex-M4
- FPU
- 100 MHz core clock
- 64 KiB program flash
- 16 KiB RAM
- 2 ADC
- integrated reference voltage source
- 6 channel PWM
- 64 pin LQFP package

## Inputs and Outputs

- Analog inputs(8):
    - DC input voltage
    - DC input current
    - DC link voltage (boosted voltage before inverter circuit)
    - internal AC voltage
    - AC voltage between AC relays
    - AC voltage at output terminal
    - AC current
    - optional: analog temperature measurement
- Digital outputs(9):
    - booster control (PWM)
    - inverter control (4 PWM)
    - AC relay control (2 (optional PWM capable))
    - green LED control
    - red LED control
- Interfaces:
    - UART
    - optional: I2C (digital temperature sensor)
    - programming interface (e.g. JTAG)

## Reference Voltage

The chosen controller features an internal voltage reference of 1.2 V with 0.25 % initial accuracy at room temperature and a maximum temperature dependency over the whole temperature range of 15 mV. This equals to about 90 ppm. These values are not highest quality so it may be necessary to use an external voltage reference. Also all external analog signals then must be scaled to a maximum of 1.2 V which reduces the signal to noise ratio.

It may be possible to use the internal reference but an external reference must be provided even if only for optional use during the qualification phase of the inverter.

An external reference voltage for the ADC will be set to 2.5 V. There are more devices available delivering this voltage and therefore cheaper devices available than devices that generate other reference voltages.
A tolerance over temperature of 30 ppm/°C is acceptable (this will cause a maximum difference of 4.5 mV at +85 °C). The initial tolerance should be better than 0.2 % (the error will then be maximum 5 mV@+25 °C).
Usable parts with this requirement and a reasonable price are available i.e. from TI LM4030 or Intersil ISL21070.
(If lower requirements are acceptable for the application there are even cheaper parts available.)

# Analog Inputs

The analog inputs for the DC and AC voltage measurement need to be designed in a safe way for the applied high voltages.

Amplifiers for the analog signals will be devices that support rail-to-rail operation on the input and output to avoid the need for a symmetric power supply (negative supply voltage).

The chosen controller supports automatic compare of ADC values so it may be possible to have a fast response to values out of limit without the need for external comparator circuits for several sources (e.g. DC link voltage or DC/AC current).

Also the ADC supports averaging which may be used for oversampling of slower signals and better immunity against noise caused by the inverter operation.

All analog input signals must be scaled for the used reference voltage. If the internal reference is used the maximum voltage is 1.195 V. For an external reference the voltage is defined as 2.5 V. The preferred implementation due to resolution and signal to noise ratio is the external reference.

## DC Input Voltage Measurement

The DC input must be designed for input voltages up to 600 V.
Resistors in MELF or Mini-MELF packages provide a safe fail mode (they fail to "open circuit"). There are Mini-MELF resistors from Vishay that are rated for 200 V operating voltage (MELF (0207) are rated for 350 V).
For a safe design at least 3 resistors must be connected in series. To be safe against soldering errors (short over one device) one additional resistor should be applied in series.
This means the voltage divider for the DC input voltage will be designed with 4 resistors with Mini-Melf (0204) package in the high voltage path and one or two resistors (depending on the needed value) connected to ground.

For internal reference the scaling is 600 V:1.195 V → 502.1:1
For external reference the scaling is 600 V:2.5 V   → 240:1

This scaling is be done by high resistance values and therefore an impedance converter is necessary to drive the ADC.

To keep the losses on the voltage divider low (<100 mW @ 600 V) the total resistance is calculated with P = U²÷R ⇒ R = U²/P = (600 V)²÷0.1 W = 3.6 M&Omega;.

All resistors will need at least 1 % accuracy.

The voltage divider with 4 resistors in series for the *high side* will then have 4 M&Omega; (*4 × 1 M&Omega;*).

To achieve the scaling for the *internal reference the low side* value of the divider calculates to 7.97 k&Omega;. The nearest value from E96 is *7.87 k&Omega;* which then leads to a scale of 508.3:1 or 600 V : 1.178 V. This ensures that for 600 V the resolution is sufficient.

To achieve the scaling for the *external reference the low side value* of the divider calculates to 16.67 k&Omega;. The nearest value from E96 is *16.5 k&Omega;* which then leads to a scale of 242.4:1 or 600 V : 2.465 V. This ensures that for 600 V the resolution is sufficient.

## DC Link Voltage Measurement

The DC link voltage measurement faces the same maximum voltages so the measurement circuit will be 1:1 identical to the DC Input Voltage Measurement (same parts and scaling).


## AC Voltage Measurements

The design of the AC voltage measurements follows the design of the DC voltage measurement. All voltage dividers will be designed with 4 resistors in the high side and 1 resistor in the low side.
The amplifier for the measurements will have an offset of half of the used reference voltage so that negative and positive voltages can be measured.
The maximum voltage for these measurements will be 400 V (peak (to peak) voltage).

## DC Current Measurement

The DC current will be measured using a shunt resistor. Since this is a design with only one DC source there are no side effects from other input rails and also this is the cheapest way to measure a current.
The shunt will be placed on the negative input. Therefore there is no high voltage difference between the ground for measurement and the shunt voltage.

The maximum DC input current is defined with 10 A. The current measurement will be designed to be able to measure at least 20 A, which may occur in certain operation points of the boost converter.

To use a small enough resistor the power across the resistor must not exceed 2 W (this is a common value for SMD parts). With 2 W and 20 A this results in a resistor value of R = P÷I² = (2 W)÷(400 A²) = *5 mΩ*.
This then delivers V = R × I = 5 mΩ × 20 A = 100 mV.

To get a good resolution this needs to be scaled to 2.5 V. The needed gain is g = (2.5 V)÷(100 mV) = 25. This is a good value and may not cause any problems regarding stability of the amplifier.

A small offset will be introduced to be able to do a Zero-Offset-Calibration in software. Therefore the gain needs to be adjusted a little to incorporate that offset and still deliver a 20 A maximum resolution.

By using the negative supply line for sensing the DC current there is one "problem". The measured voltage gets smaller (more negative) with higher current relative to measurement ground.
Therefore (measurement/signal) ground is defined the potential after the DC shunt relative to the negative supply terminal. ⇒ GND—[shunt]—(−Terminal).
This means the amplifier must be designed in a way that transforms a negative voltage to a positive voltage relative to measurement ground.

## AC Current Measurement

For the AC current measurement the same approach as for the DC current measurement does not work.
The AC voltage has a specified maximum of about 400 V and a typical maximum of about 325 V against measurement ground, so there must be an insulated approach.

Possible solutions:

### Allegro ACS722LLCTR-20AB-T

This device provides a simple interface and also the required insulation strength (only basic insulation required).
The device is available in different current ratings (5, 10, 20 and 40 A) and with unipolar or bipolar output.
For our application we choose the 20 A bipolar type which should give us enough headroom beyond the max. 10 A nominal AC output current.

The device has an offset of ½ V_in. The device is powered with 3.3 V which means the output is centered around 1.65 V.
With 2.5 V maximum input voltage to the ADC this would mean a loss of resolution due to the non-symmetry relative to the ADC voltage range.

To work around this and also to guarantee a precise output voltage there are two measures to use this device:
* provide a stable input voltage to the sensor and
* scale the output down to 0..2.5 V. 

Since we already have a reference voltage we can use it to feed it into an operational amplifier and scale it up to precisely 3.1 V. The sensor needs minimum 3.0 V and with some tolerance to the 3.3 V power supply this should provide us with enough margin even in a worst case situation.
An operational amplifier with a PNP transistor can act as a low cost LDO for this use case. alternatively an adjustable precision LDO could also be used.

The output signal of the current sensor needs to be scaled down then from 3.1 V to 2.5 V max. The corresponding voltage divider then has a value ratio of 1:0.24 (for example 1 k&Omega;:240 &Omega;). This will be followed by a impedance converter (OP) to provide the necessary drive strength for the ADC. The sensor output needs at least 4.7 k&Omega; output resistance so the actual resistor combination must meet that requirement while fulfilling the required ratio.

# Power Supply

Requirement [OSSI-3002][1] defines that the inverter will not be tied to a utility grid. Therefore the sole supply for the inverter and all the electronics is the DC source.

The requirement [OSSI-2002][1] defines that modules starting with 100 W should be usable with the inverter. Therefore the supply for the inverter electronics/power electronics must be able to start with a DC input voltage of about 15 V. (research showed that modules with such low output power have a Vmpp of about 18 V)

The requirement [OSSI-2003][1] defines a maximum DC input voltage of about 600 V.

That would require the power supply to run over a input voltage range of 1:40.

For a maximum output voltage of 240 VAC a DC link voltage of at least 340 VDC is required. For 15 VDC input voltage the boost converter must push this voltage to a voltage about 23 times higher. A good average for the worst case efficiency factor η of a boost converter is assumed at about 80 %.
Therefore after the boost stage the available power left is 80 W. The electronics and power electronics will probably need about 5 W. Then 75 W are left. If the inverter bridge has an efficiency of 96 % or better then only approximately 72 W are available at the AC output. This may be enough to supply low power devices like radio or battery chargers.
*It stands to discussion if the requirement of 15 V lowest DC input voltage is achievable with a reasonable design effort.* (os-si-man, 2015-03-22)

## Rail Voltage Supply

To limit the need for regulators capable of high input voltages the DC input voltage of the inverter will be regulated to a rail voltage of 15 V because the required startup voltage of the inverter is defined at 15 V. Also IGBT gates are commonly driven with 15 V so this voltage will be directly used for this purpose too.
An under-voltage lockout that disables all dependent circuitry will be generated at 13 V.
All connected circuitry must be able to operate safely within this voltage range.

### VIPer16
ST produces the [VIPer16 device](http://www.st.com/web/catalog/sense_power/FM142/CL1454/SC432/SS1635/PF219981) that may be able to provide the needed power. This device has an adjustable output voltage from 3.3 V up and an output current limit of 0.38 A.This means with 15 V output voltage this device can deliver maximum 5.7 W. Also the starting voltage of the device is typically 50 V, which may be too high regarding the startup voltage of the inverter.

Before a decision for a specific part is possible the necessary power needs to be estimated.

Main power drains:
- AC bridge (≈ 4 W max.)
- AC relays (1 W)
- DC booster stage (0.1 W)
- main controller with analog input circuitry (90 mW: controller: max. 25 mA@3.3 V + 8 analog channels × max. 1 mW)

### UC2845A

A better alternative may be the [UC2845A](http://www.ti.com/product/UC2845A) from Texas Instruments.
The TI Webench tool states that the device can provide +15V output voltage from input voltages from 18 V to 600 V.

The device has an undervoltage lockout function that will activate the device when a voltage of >8.4 V is applied to its VCC pin. When the supply voltage drops below 7.6 V the device will shut down.

The VCC pin is internally clamped to 34 V. It can be connected to high voltage provided a resistor is connected in series to the supply.

The resistor value is calculated _R_vcc(max)_ = (_V_in(max)_ − _V_cc(max)_ ÷ (_I_vcc_ + (_Q_g_ × _f_sw_))_. (For _f_sw_ and _Q_g_ see below).

#### Startup Voltage

_R_vcc(max)_ = (600V − 30V) ÷ (0.025A + (6.1nC × 253kHz)) ≈ <u>21.5 kΩ</u>.

At 600 V this results in 570 V drop over the resistor. At 25 mA this means 14.25 W losses. Not only does this produce a lot of heat it also lowers the efficiency of the inverter. So this is definitely not a solution for the normal operation and only feasible for startup. After startup we can supply the controller from its generated +15 V voltage.

So we need to disable the startup voltage after the controller runs to prevent excessive heat. A resistor that can reliably "burn" 14.25 W is a mechanically big device. A better solution for this challenge is to use a power transistor with a heat sink. This approach also provides always the optimum supply voltage for the controller regardless of the actual value of the input voltage.

The maximum operating current of the PWM controller is 17 mA. These 17 mA reduce the power requirement for the series resistance to (600V − 15V) × 0.017A ≈ <u>10 W</u>.

We can use the same transistor (N-channel MOSFET AOD1N60) that is planned for the switching circuit for this linear regulating circuit too. The high side "pull-up" to the gate needs to be designed in a safe way. This means we need to take the same approach like in the measuring circuit: 4 resistors in series, so that a short over one resistor does not cause a too high voltage/current at our low-voltage rail.

A 15 V Zener diode on the source will drive the base of a NPN transistor. The emmitter of the NPN is connected to ground. The collector of the NPN transistor is connected to the gate of the MOSFET and will pull it down when the voltage on the source gets high enough.

To switch the linear regulator circuit off a diode will be connected from +15V to the base of the NPN. A second diode will be connected in series to the Zener diode to prevent current flowing in undesired paths.

#### Operation Frequency 

The operation frequency is set by a resistor/capacitor combination (Rt/Ct). With arbitrary chosen 250 kHz and a capacitance of 1 nF we get:

_Rt_ = 1.72 ÷ (250000 × 1 × 10^(−9)) = <u>6880 Ω</u>.

The next value in the E series is 6800 Ω. With this value we will get a frequency of _f_ = 1.72 ÷ (6800 × 1*10^(−9)) ≈ <u>253 kHz</u>.

#### Current Sensing

The current is calculated with _I_sense=1V÷R_sense_ .

If we provide 15V/1A on the output of the power supply we need approximately 1A at 18 V on the input. (With rising input voltage this value drops.)

Therefore, we set the current limit to 2.5 A (maximum duty cycle is 50%). This results in a sense resistor of _R_sense_=1V÷2.5A=<u>0.4 Ω</u>. The relatively high detection voltage of 1V requires bigger packages for the resistors. The MELF package provides the required power rating. Three resistors with 1Ω, 1Ω and 2Ω connected in parallel result in the required value of 0.4 Ω.

#### Output Voltage Feedback Divider

Because we do not need an isolated output of the power supply we can directly use the output voltage for feedback with a voltage divider. The internal voltage reference is 2.5 V. To get 15 V output voltage we define the lower resistor value with 10 kΩ. This results in the upper resistor value of _R_upper_ = (15 V ÷ 2.5 V − 1) × 10 kΩ = <u>50 kΩ</u>.

#### Transformer

It seems no catalogue part is available readily for this power supply design. So we must dig deeper how to define the transformer for our power supply.

As a start we can use [a guide by Rohm Semiconductors](https://micro.rohm.com/en/techweb/knowledge/acdc/acdc_pwm/acdc_pwm01/940/).

The design guide from TI for the PWM Controller gives us the required minimum primary inductance with _L_pm_ ≈ <u>60 µH</u>.

Since our requirement is less than 30 W output power we can go with a EI25/EE25 transformer core (good up to 30 W according to the Rohm paper). For the following calculations we take a E25/13/7 core from TDK.

With the formulas from the Rohm paper we need to design with 3.3 A peak input current and 4 A peak output current.

Because of the chosen switching frequency of ≈250 kHz we need a N87 material (TDK terminology). A core with an air gap is required because of the flyback topology where a DC current may flow through the primary winding in continuous mode. So we design with a 0.1 mm air gap transformer.

The formulas from the TI datasheet and the Rohm paper provide us with a required primary winding of 11…15 turns.

The output voltage of 15 V vs. the minimum input voltage of 18 V define the turns ratio of _N_ps_ = _V_in_ ÷ _V_out_ ≤ 1.2

With 15 windings primary this results in 12.5 = 13 windings secondary. The resulting turns ratio is therefore 1.15.

The required wire for the turns needs a minimum diameter of 0.5 mm (AWG24) for low enough losses and low temperature rise. However, datasheets show that at least AWG21 (∅ 0.72 mm) is required for 1.2 A to stay within the recommended current rating of the wire for transformers.

However, the high switching frequency of 250&#8239;kHz causes a skin effect in the wire (see [Wire Sizes @ Powerstream.com](https://www.powerstream.com/Wire_Size.htm)). Therefore, we must use multiple strands of AWG30 wire to use the whole copper cross section. AWG30 provides 0.0507&#8239;mm² cross section. AWG21 provides 0.412&#8239;mm².

Going from there: _N_ = _A_AWG21_ ÷ _A_AWG30_ = 0.412&#8239;mm² ÷ 0.0507&#8239;mm² = 8,126 ≈ <u>8</u>

So we need to make the primary and secondary windings with 8 strands of AWG30 wire to achieve the current rating for the given switching frequency.

The wires need a double insulation to prevent short between primary and secondary windings. Especially at high input voltages this could lead to destruction and possible harm to the operator.

For small board space a vertical transformer body will be used.

The transformer windings will be connected in such a way to the footprint that an accidental wrong placement will not connect the windings on the wrong side. I.e. for a given footprint with 5 pins on each side: on the primary side pins 1 and 5 will be used, on the secondary side pin 7 and 9.

To minimize parasitic capacitance between primary and secondary windings (most important for high-side supplies) the primary and secondary winding will be placed side-by-side on the transformer bobbin core with opposite winding direction (see [US6239557B1](https://patents.google.com/patent/US6239557B1/en) for explanation. Since this is not a commercial product, we can use this).

#### Switching Transistor

The switching transistor must be able to operate up to 600 V. A possible candidate is the AOD1N60 from Alpha&Omega Semiconductors. It has as Drain Source voltage rating of 700 V, can carry 1.3 A and has a low gate charge of typically 6.1 nC. There are also AOD*2*N60 or AOD*3*N60 available with higher current ratings if necessary.

## Electronics supply

**Required voltages:**

- Analog circuits and digital drivers: t.b.d. V
- Controller circuit: 3.3 V
- External interface circuitry: t.b.d. V

## 3.3 V supply

The main controller requires a single supply voltage of 3.3 V. For the main controller this voltage can be as low as 1.71 V and as high as 3.6 V. The JTAG requirements of the controller limit the lowest voltage to 2.7 V.

The main controller datasheet states a maximum current consumption of less than 25 mA.

For a linear power supply this would mean a power dissipation of about (15 − 3.3) V * 25 mA= 11.7 V * 25 mA = <u>292,5 mW</u>. The efficiency would be (3.3 V) ÷ (15 V) = 22%.
The efficiency is really low. But the losses are also small so a linear power supply would be the preferred choice because of the low cost of it and the robustness and the low risk of EMI emissions. A LM317 or similar will be used.

A step down converter would be much more complex, more expensive and yield more risk of EMI emissions.

## High Side Inverter Switch supply

The high side switches of the voltage inverter need a galvanically isolated power supply. The switches operate at about 400 V typically but up to 600 V according to the requirements.
This means the power supply for them must be designed to withstand 600 V with functional isolation which means ≈3 mm creepage distance between the different potentials (Low Side/electronics voltage and both high side potentials).

The first design decision is that both high side supplies are powered by a single transformer with one primary and two secondary windings.
The transformer size chosen for the [Rail Voltage Supply](##rail-voltage-supply) provides a package that has 5.08 mm pin spacing. With 5 Pins in a row we can use the first 2 pins for one supply, leave one pin open and use the last 2 pins for the second supply.

The transformer is driven by a MOSFET half-bridge. The challenge with this is, that MOSFETs can be activated by parasitic effects in this configuration. Therefore the MOSFETs used in this case must be evaluated with a simulation to prevent a short circuit of the +15&#8239;V power rail, which in turn would prevent the operation of the inverter.

The chosen MOSFETs for the driving stage are SQ2318AES from Vishay. During commutation (high side MOSFET goes off, low side MOSFET is not active yet and vice versa) the body diode of the MOSFET must carry some current. The SQ2318AES is rated with 3.8&#8239;A continous diode current, which is more than enough for this application.

The MOSFETs are driven by a half-bridge driver from TI: LM5104.

The input frequency to the LM5104 is 100 kHz with a duty cycle of 50%. Simulation shows that with a 4.84&#8239;µs pulse width the half-bridge circuit performs fine. This means the turn-on delay needs to be (5 − 4.84)µs = <u>160&#8239;ns</u>. This delay is set with **R_T** which then needs a value of **68&#8239;kΩ**.

### Transformer

The transformer body is the same as for the Rail Voltage Supply. Therefore we can use the same formulas for the calculation of the required windings.

The primary inductance was simulated with 600&#8239;µH. The E25 core with 0.1&#8239;mm air gap has an AL value of 489.

With the formula _N_ = √((_L_ × 10<sup>9</sup>) ÷ AL) we get _N_ = √((600&#8239;µH × 10<sup>9</sup>) ÷ 489&#8239;H) = <u>35</u>.

We need a winding ratio of 2.5 to get a high enough output voltage. This gives us 35 × 2.5 = 87.5 ≈ <u>88</u> windings.

With 2&#8239;W maximum output power at 15&#8239;V the required output current is about 2&#8239;W ÷ 15&#8239;V ≈ <u>133&#8239;mA</u>. We can go with a wire width of 0.32&#8239;mm (AWG28) (0.08&#8239;mm²). This requires 88 × 0.1&#8239;mm² = <u>8.8&#8239;mm²</u> core opening. The E25 provides a 62&#8239;mm² window for windings. Two secondary windings need about 18&#8239;mm².

The primary which requires a higher current rating needs 2 parallel strands of 0.40&#8239;mm (AWG26) (due to the switching frequency of 100 kHz). This gives us 2 × (0.128&#8239;mm² × 35) ≈ <u>9&#8239;mm²</u> of needed space for the windings.

Does this all fit onto the chosen E25 core? 62&#8239;mm² − 9&#8239;mm² − 18&#8239;mm² = <u>35&#8239;mm²</u>. So we have enough room to fit our windings onto the chosen transformer size. Great. :)

If we go with the same transformer but without air gap – since we can make sure we don't provide any DC across the primary coil – the required windings are much lower. For a N87 core due to 100 kHz switching frequency:

For the primary coil: _Np_ = √((600&#8239;µH × 10<sup>9</sup>) ÷ 1850&#8239;H) = <u>18</u>

For the secondary coils: _Ns_ = 2.5 × _Np_ = 2.5 × 18 = <u>45</u>

Therefore we need even less space for the windings, E25 core is the transformer we use.

## Transfomer Calculations (Wires)

If we are going to use the same wire as for the first transformer (AWG30) we can reduce the number of different types of wire.

This would mean: <br />
Replace secondary windings AWG28 (0.080&#8239;mm²) with _A_AWG28_ ÷ _A_AWG30_ = 0.08&#8239;mm² ÷ 0.0507&#8239;mm² = 1.58 ≈ <u>2</u> strands of AWG30 wire.<br />
Replace primary winding 2 × AWG26 (2 × 0.128&#8239;mm²) with 2 × (_A_AWG26_ ÷ _A_AWG30_) = 2 × (0.128&#8239;mm² ÷ 0.0507&#8239;mm²) = 5.05 ≈ <u>5</u> strands of AWG30 wire.

For the E25 core the wire lengths could be estimated as follows:

The bobbin is 9.4 mm wide for the most inner layer, the most outer layer can be 17.4 mm wide.<br />
If we want the primary and secondary windings beside each other (for the Rail Voltage supply) on the bobbin the maximum width of the winding can be about 7.5 mm.<br />
The wire diameter of AWG30 is 0.254 mm.<br />
⌊7.58&#8239;mm ÷ 0.254&#8239;mm⌋ = ⌊29.5⌋ = **29** wires that fit on each layer.

For the **Rail Voltage Supply transformer** the required number of wires is:<br />
15 windings primary with 8 strands = 120 wires. This results in 5 layers of wires.<br />
13 windings secondary with 8 strands = 104 wires. This results in 4 layers of wires.

For the High Side Inverter Switch supply with a gap-less transformer the 3 windings side by side the available width for each winding goes down to 5 mm.<br />
This gives us ⌊5&#8239;mm ÷ 0.254&#8239;mm⌋ = ⌊19.7⌋ = 19 wires that fit on each layer.

18 windings primary with 5 strands = 90 wires. This results in 5 layers of wires.
45 windings secondary with 2 strands = 90 wires. This results in 5 layers of wires for each secondary.

Keep in mind that these calculations are only meant for an estimation of the required wire lengths. There might be practical considerations to deviate the actual wire layout from the schema above.

So the lowest layer of wires has a lenght of about 4 × 9.4 mm.<br />
The length of one side of the second layer is determined by the diameter of the wire. This length is: 9.4 mm + (2 × 0.254 mm) = 9.908 mm.<br />
For the next layer this is analogous.

So we can calculate the rough length for one whole coil as follows:

_a_: inner length (9.4 mm)<br />
_D_: wire diameter (0.254 mm)<br />
_N_layer_: number of wires per layer<br />
_layer_: number of calculated layer<br />

first layer: _l_wire_n_ = _N_layer_ × 4 × _a_ 
all higher layers: _l_wire_n_ = _N_layer_ × 4 × (_a_ + 2^(_layer_−1) × _D_)

_L_ = _l_wire_1_ + _l_wire_2_ + … + _l_wire_n_ 

So for our two transformers we get the following lengths:

T1 primary:  6.33 m <br />
T1 secondary: 4.77 m

The required transformer cross section is (120+104) × 0.0507 mm² = 11.36 mm². This is less than the available 62 mm².

T2 primary:  4.15 m<br />
T2 secondary 1: 4.15 m<br />
T2 secondary 2: 4.15 m<br />

The required transformer cross section is 3 × (90 × 0.0507 mm²) = 13.64 mm². This is less than the available 62 mm².

As a result for the required wire we need at least 23.55 m wire length. This does not include the length required for the connection to the tranformer terminals. But gives us an indication how much wire we need to buy.

# DC Stage

## DC EMI Filter

The DC EMI filter has the job to prevent any frequency generated by the inverter to be emitted through the DC connection.
It also must protect the inverter from dangerous voltages which may occur during thunderstorms when a lightning strikes nearby.

## DC Booster

The DC Booster has the job to generate a high enough (link) voltage in the intermediate circuit for a sufficient AC output voltage.
It needs to operate from 15 VDC input voltage to about 350 VDC and must not be damaged by voltages up to 600 VDC.
There seems to be no clear advantage or disadvantage using MOSFET or IGBT as a semiconductor for the booster.

Regarding the maximum DC input current of 10 A an IGBT with <2 V V_CE has lower losses (about 20 W) than a MOSFET with 0.5 &Omega; R_DSon (about 50 W). And even at only 5 A the IGBT is better with 10 W vs. 12.5 W.

Because we expect lower input voltages with only some solar cells attached the booster will see high duty cycles to boost the input voltage to the working voltage. This means the conduction losses are more important than switching losses (i.e. turn-off losses at the IGBT).

Because we aim for at least 16 kHz switching frequency the switching losses are almost identical between MOSFET and IGBT.

Therefore the booster circuit will be designed around an IGBT. 

Using LTspice as a simulation tool showed that not many manufacturer provided IGBT spice models work well with it. The only ones that could be used to simulate the driver circuit were from ON semiconductor. This does not necessarily mean the circuit will be designed with ON components. The actual IGBT will be chosen according to the current and voltage requirements.

The driver circuit will in a first attempt be designed with discrete components. This is due to the price of integrated gate drivers. Also discrete components allow for more alternatives than a special component, which may be an advantage when sourcing is a problem. 
With the current implementation with discrete MOSFET components the minimum active period of the IGBT is about 1.5 us. At 16 kHz this means the minimum PWM duty cycle is 2.4% (even if the applied PWM is at 0.5 µs(0.8%)). Also the turn-on delay is at about 0.5 us. The maximum PWM duty cycle is defined by the IGBT which needs a turn-off duration of at least 1 µs which at 16 kHz means the duty cycle must not exceed 97% for proper boost operation.
The power consumption of the circuit is according to the simulation about 100 mW peak in continuous operation.

The simulation of the booster circuit showed that the inductor for the boost converter needs a inductance of about 470 µH for low input voltages. ([The calculator on this site](http://www.daycounter.com/Calculators/Switching-Converter-Calculator2.phtml) reports ≈400 µH, so this seems to be not too far off). The final inductor will need a inductance between 0.4 and 1.0 mH.

It also shows that low input voltages limit the available output power. So while it may be possible to work with low input voltages of about 20 V it may lead to losses inside the inverter that completely consume that low energy from the source. We should aim for at least 80 V input voltage for usable AC output.

Due to the relatively low switching frequency of 16 kHz and the maximum current of 10 A there seems to be no catalog part available. This means the inductor needs to be a custom component with a defined core and appropriate winding.

An additional problem then is the mounting of the inductor in the enclosure or on the board.

Due to the challenges written above it may be easier to design the booster circuit with a transformer. Since the first implementation aims at about 300 W output power only up to 3 solar panels may be connected to the input.

Solar panels with 100 W output power have about 18 V working voltage. 3 of them combined provide about 54 V working voltage and a little more than 60 V open circuit voltage. A 300 W module has a working voltage of about 38 V and an open circuit voltage of about 46 V.

The link voltage must always be at least 230 V * √(2) + 20 V = 345 V for sufficient output voltage. With an input voltage range from 15 to 55 V this means the input voltage must be boosted by a factor from 5 to 23. 

## Link Voltage Buffer

The link voltage buffer has the job to hold enough energy for the AC inverter to work with the rated output current at the rated AC voltage (depending on the available DC power).


# AC Stage

## Inverter Bridge

The inverter bridge generates the AC voltage with the rated AC current. It should provide a signal that shows if the maximum current is reached so that the main controller can react accordingly.

The inverter bridge will be designed with IGBT devices because this is the current state of the art. It will be realized with discrete devices not with modules because modules have a high price tag and there are only few modules available.

The IGBT will have a voltage rating of 600 V and a minimum current rating of 10 A.

The supply for the high-side switches can be realized with bootstrapping or it can be done with an isolated power supply. It needs to be evaluated which is the best suited approach for this design.

### Inverter Bridge IGBT selection

Some components that are available in single quantities that seem to fit to the requirements at Digikey below 2€/each:
* [STGF10M65DF2](https://www.digikey.de/en/products/detail/stmicroelectronics/STGF10M65DF2/7313439)
* [AOTF10B65M1](https://www.digikey.de/en/products/detail/alpha-omega-semiconductor-inc/AOTF10B65M1/5323056)


## AC Relays

The AC relays provide a safe disconnection from the connected grid. They must be able to carry the rated current at the highest inverter temperature.

There are several relays for a good price available that can carry up to 10 A AC and need a control voltage of 12 V (i.e. TE and Omron are possible suppliers). However those relays are only single pole. For a safe disconnection of the inverter circuit from the AC output 4 of those relays are necessary. Relays with two poles are rare and very expensive.

Each of those relays needs up to 400 mW to close. However this power is only needed during the closing phase. To stay closed the relays afford a lower voltage (about 75%) and therefore the power needed is also smaller.

Because there is only the ohmic resistance effective Ohms Law applies:
P = U²/R

Since the resistance does not change the relative power can the be calculated by
dP = (dU)² and therefore dP = (75%)² = 56.25%.

So when each relay needs 400 mW to close it then needs only 225 mW to stay closed. For all relays we need 900 mW permanently.

To achieve this we would need a switching power supply for the relay hold voltage otherwise we would still need the 1.6 W to supply the relays. If the power supply can achieve a efficiency of 90% the whole power needed for the relays would then be 1 W.

An alternative approach would be to control the relays with a PWM signal. The chosen controller only provides 6 PWM channels so a direct PWM for each relay (or even relay group) is not possible. But it may be possible to use the remaining PWM channel (4 are used for the AC bridge, one for the step-up converter) for the generation of the hold voltage for the relays. This would require an additional ADC input to control that voltage. From a cost view this could be better than using a dedicated switching power supply, so this option must be evaluated before going for the dedicated power supply.

If for some reason there is no need for a secure disconnect (e.g. the user always disconnects DC before doing anything on the inverter) It may be sufficient to use only one set of relays (2) to achieve the AC disconnect. However the design must enable to mount all of the required parts.

The first implementation will be done using relays from Tyco (Part.No. 1461402-6). This relays contacts are rated for 2500 VA and therefore meet the power requirements.The insulation requirements also fit.



## AC EMI Filter

The AC EMI filter blocks the higher frequencies that occur due to the functional principle of an inverter.
The AC EMI filter must let pass the grid frequency of maximum 60 Hz and block sufficiently all higher frequencies to prevent disturbances e.g. of radio operation or broadcast receivers.

Inductors used in the filter must have an current rating of at least 10 A.
Capacitors used in the filter must have an voltage rating of at least 410 V (240 V×1.2×√(2)=407 V). 


[1]: https://github.com/transistorgrab/OSSI/wiki/The-Requirements