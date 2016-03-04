Some discussions with people regarding the usefulness of an Open Source Solar Inverter(O.S.S.I.) lead to some considerations what could be an application for such a device.
Just to be named Solar Inverter does hide some side uses of the same hardware with only a different firmware/software.

The first use case is as the name suggests an inverter that is connected to a <abbr title="Photo-Voltaic">PV</abbr>-panel and generates an AC Voltage.

[[https://github.com/transistorgrab/OSSI/tree/master/documentation/images/OSSI_use_case_solar_ac.png|alt="Solar in - AC out"]]

But there are a lot more possibilities:
- Use a wind turbine as (DC) input source
- Use a battery bank as (DC) input source
[[https://github.com/transistorgrab/OSSI/tree/master/documentation/images/OSSI_use_case_wind_ac.png|alt="Wind DC in - AC out"]]
[[https://github.com/transistorgrab/OSSI/tree/master/documentation/images/OSSI_use_case_battery_ac.png|alt="Battery DC in - AC out"]]

As for the output: the inverter is not limited to generate AC voltages. In an AC grid the inverter must ensure that there is no DC flowing into the grid.
But the "inverter" can generate also DC output, with the right software.
Then some additional use cases come into mind.

Generate from any of the above input sources:
- AC for direct supply to AC devices like refrigerators or water pumps with any desired voltage or frequency
- DC for charging a battery (bank). The inverter already has a current and a voltage sensor at its output. With the right algorithm at least lead batteries should be safely to charge. Li-Ion batteries would require additional communication with the Battery Management System of the battery pack, because with this type of battery every cell of the pack needs to be monitored to not damage or destroy the battery pack.
- DC for DC devices like 12 V devices for car use like radios 

[[https://github.com/transistorgrab/OSSI/tree/master/documentation/images/OSSI_use_case_solar_battery.png|alt="Solar in - Battery out"]]
[[https://github.com/transistorgrab/OSSI/tree/master/documentation/images/OSSI_use_case_solar_dc.png|alt="Solar in - DC out"]]

So it may be possible with the same O.S.S.I. to charge a battery (bank) during the day with solar power and provide any desired output at night from that battery (bank).