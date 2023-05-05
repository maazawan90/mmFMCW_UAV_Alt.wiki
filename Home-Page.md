# Introduction:
A mmWave FMCW (Frequency Modulated Continuous Wave) radar altimeter is a type of altimeter that uses radar technology to measure altitude. It operates at millimeter wavelengths, typically between 24 GHz and 81 GHz, and uses FMCW radar technology to measure altitude by transmitting a frequency-modulated signal and measuring the difference in intermediate frequency extracted from the reflected signal.

Compared to barometric and GPS altimeters, mmWave FMCW radar altimeters have the advantage of being able to provide highly accurate altitude measurements even in adverse weather conditions or in situations where GPS signals may be attenuated. However, their true potential is exercised during aircraft landing. There are minimum altitude requirements for commercial aircraft and UAVs when approaching for landing. The exact minimum altitude varies depending on factors such as the aircraft type, airport procedures, and weather conditions, but in general, commercial aircraft are required to maintain a minimum altitude of 1,000 feet above the ground level (AGL) when approaching for landing. UAVs, on the other side see a much relaxed requirement of only 400 feet AGL.

In UAV applications, mmWave FMCW radar altimeters can be used in unison with barometric and GPS altimeters to provide redundancy and increase safety. By using multiple altitude measurement devices, UAV operators can ensure that they have a complete picture of the UAV's altitude, and can make informed decisions about how to operate the UAV safely and effectively.

Overall, mmWave FMCW radar altimeters have proven to be highly effective and reliable for altitude measurement in UAV applications. They can provide highly accurate and real-time altitude information, which is critical for safe and effective UAV operation

The project aims to develop a functional prototype of a full fledge mmwave Radar Altimeter for use on commercial UAVs.
Subsequent sections will cover the operational requirements, development methodology, test and evaluation and eventually declaring the project fit for actual use. Succesful culmination of project with desired results will lead to an open resource repository with implementation of open science practices.
# Operational Requirements
Rationalisation of operational requirements stems from the need to keep them as close to real use cases as possible. Potential use cases are either commercial UAVs or commercial aircraft. As highlighted in the previous section, one of the critical requirement is ability of radar sensor to detect the surface of earth from a certain altitude. The maximum value of this altitude defines the range of altimeter. Commercial aircraft in their landing approach can accelerate to velocities as high as 240 Kph. It is at this period in aircraft flight when the requirement of swift altitude update rate is highest. 
# Literature Review
Literature review encompasses exploration of potential use cases of mmWave FMCW Radars for terrain sensing and altitude measurement in UAV applications.
Literature yields tremendous potential of automotive grade commercial off the shelf(COTS) Radar sensors for range estimation.
Famous manufacturers include Texas Instruments,Infineon, Analog Devices, NXP Semiconductors, STMicroelectronics, and Qualcomm.
After much deliberation and thought process, Texas Instruments AWR1642 was finalized for its promising specifications and wide operating temperature range. The sensor has all the essentials to meet operational requirements cited in the relevant section.
Exploration of potential use cases was a confidence booster for the execution of said project.
Datasheet of AWR1642 is provided in the relevant section of the project.
Moreover, effort has been focused on development and implementation of a cheap, rugged and qualified product.
Currently, the short term goal is development of first prototype capable of taking static measurements in a lab environment.
