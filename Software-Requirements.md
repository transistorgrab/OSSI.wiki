Here are the requirements for the software of the inverter listed. These that are ether derived from [[The Requirements]] or are dictated by hardware design decisions.
Also features that have no link to other requirements are to be listed here for reference what should or must be implemented in the inverter software.

<div style="background-color:#f0f0f0; font:8pt #505050;padding: 5px">The schema for requirement IDs is a text tag followed by a "-" sign follow by a number.
Numbers start with 4 digits with the section number at the 4th digit. Requirements in the same section all have the same first digit(s) with the last 3 digits increasing with each requirement.
E.g. the first section will be "1000" with the first requirement being "1001". The second section is then "2000" with the first requirement in this section beeing "2001" and so on.) </div>

Requirement ID | Description | Status | implements
---------------|-------------|--------|-----------
**SOFT-1000**| **Debugging**| |
SOFT-1001    | The software must provide an interface (e.g. UART, USB…) for debugging, readout of system parameters, setting of system behaviour via parameters… | open |
SOFT-1001-1  | The access to this parameters must be limited to the local interface and not be accessible via any optional communication interface| open |
 | | |
**SOFT-2000**| **Updating**| |
SOFT-2001    | The controller software should be easy to update without special programming hardware. This may be done via a communications interface or a USB memory device. | |
 | | |
**SOFT-3000**| **Control requirements**| |
SOFT-3001    | The software must not run on a not approved hardware version of the inverter board. It may generate a signal on **one** dedicated output to display that condition.| |
SOFT-3002    | The signals to the inverter bridge must be handled with special care. It must not happen that two signals going to the same branch of the inverter bridge are active at the same time. This would destroy the inverter. If the chosen controller supports mutual locks of two signals that must be utilized.| |
 | | |