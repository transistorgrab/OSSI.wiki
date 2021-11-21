This page collects all top requirements that describe a "black box" inverter.

Finer, derived requirements are collected in the requirements for the respective sub-project:
- [[Software Requirements]]
- [[Hardware Requirements]]
- [[Mechanical Requirements]]

<div style="background-color:#f0f0f0; font:8pt #505050;padding: 5px">The schema for requirement IDs is a text tag followed by a "-" sign follow by a number.
Numbers start with 4 digits with the section number at the 4th digit. Requirements in the same section all have the same first digit(s) with the last 3 digits increasing with each requirement.
E.g. the first section will be "1000" with the first requirement being "1001". The second section is then "2000" with the first requirement in this section beeing "2001" and so on.) </div>

Requirement ID | Description | Status
--- | --- | ---
**OSSI-0000** | **General Requirements** |
OSSI-0001 | The design of the inverter should aim to use standardized parts or parts where a second source is available or parts that can be easily manufactured locally to ensure a wide distribution of the design. |
 | | 
**OSSI-1000** | **Licensing** |
OSSI-1001    | The Open Source Solar Inverter will be implemented using preferably Open Source [[Tools]]. |
OSSI-1002    | The software components will be licensed under the MIT license|
OSSI-1003    | The hardware / electronics / electrical components will be licensed under the "[CC BY SA](https://creativecommons.org/licenses/by-sa/3.0/legalcode)" license or if required under an Open Source Hardware license |
OSSI-1004 | Documentation or art material will be licensed under "[CC BY SA](https://creativecommons.org/licenses/by-sa/3.0/legalcode)" |
OSSI-1005 | **During the design process there must be a strong regard towards patents. if there are patented approaches for some design goal it must be done in a way that is not covered by the respective patent. If this is not regarded it would prevent the manufacturing and sale of the design.** |
 | |
**OSSI-2000** | **Photovoltaic/DC Requirements** |
OSSI-2001    | The inverter should provide only one DC input. |
OSSI-2002    | The inverter should run with small solar panels starting with 100 W output power |
OSSI-2003    | The inverter should be able to accept up to 600 V input voltage (market standard) |
OSSI-2004    | The inverter may incorporate a DC switch |
OSSI-2005    | The inverter should be connected to the DC source(s) using standard connectors. |
OSSI-2006    | The maximum allowed DC input current may not exceed 10 A. (There are currently no PV modules that can deliver such a high current.) |
OSSI-2007    | The inverter should always be able to drive the solar generator in the maximum power point (MPP). |
OSSI-2008    | The inverter must have an option to set an undervoltage lockout. (If operating as battery inverter it must be ensured that the battery is not exhausted.)|
 | |
**OSSI-3000** | **AC Requirements** |
OSSI-3001    | The inverter should provide up to 2.1 kW of output power (AC) |
OSSI-3002    | The first iteration of the inverter will not be utility grid tied (island system) |
OSSI-3003    | The output AC voltage must be adjustable in a range of 110..240 V. |
OSSI-3004    | The AC frequency must be adjustable between 50 and 60 Hz. |
OSSI-3005    | The output power should be able to supply a short term overload e.g. for start-up of motor applications like pumping systems or ventilation |
OSSI-3006    | It should be possible to connect two or more inverters in parallel to the same grid phase. |
OSSI-3007    | It may be possible to utilise three inverters to provide a three phase grid. |
OSSI-3008    | The maximum output AC current may not exceed 10 ampere RMS. |
 | |
**OSSI-4000** | **User Interface Requirements** |
OSSI-4001    | There must be a green light that indicates operation of the inverter. |
OSSI-4002    | There must be a red light that indicates an error state of the inverter. |
OSSI-4003    | There may be an additional display/light that gives further information. |
OSSI-4004    | There may be an additional external communication interface for further interaction with the inverter (e.g. Ethernet, WLAN, serial, USB…) |
OSSI-4005    | There must be an interface for configuring the operation mode of the inverter (e.g. 50/60 Hz, AC voltage…) |
 | |
**OSSI-5000** | **Environmental Requirements** |
OSSI-5001    | For outdoor use the inverter must be able to operate in a temperature range of −25..+55°C |
OSSI5002    | For indoor use the inverter must be able to operate in a temperature range of −5..+55°C |
 | |
**OSSI-6000** | **Safety Requirements** |
OSSI-6001    | The inverter housing must fulfill at least an IP rating of IP41 |
OSSI-6002    | In case of "loss of control" (undesired behaviour of the inverter controller) there must be a mechanism that disconnects the inverter circuit from the grid. |
 | |
**OSSI-7000** | **Legal Requirements**
OSSI-7001    | For CE qualification the inverter must fulfill the EMI requirements defined by DIN EN 61000 Parts -4-2, -4-3, -4-4, -4-5, -4-6, -6-2 and -6-3. |
OSSI-7002    | For safety requirements the standard EN 62109 -1 /-2 must be fulfilled. |
OSSI-7003    | For the U.S. the inverter must comply with UL1741 requirements. <br />For future releases the UL 62109 may apply. |
OSSI-7004    | If there is a wired communication interface requirements from EN 60950 must be fulfilled. |
OSSI-7005    | In the case of a wireless interface |
OSSI-7005-1  | for CE the requirements of R&TTE and EN 301489-1 /-17, EN 300328 and EN 62311 must be fulfilled |
OSSI-7005-2  | for U.S. the FCC requirements must be fulfilled. |

More requirements as they come…