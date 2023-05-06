# Introduction:
A mmWave FMCW (Frequency Modulated Continuous Wave) radar altimeter is a type of altimeter that uses radar technology to measure altitude. It operates at millimeter wavelengths, typically between 24 GHz and 81 GHz, and uses FMCW radar technology to measure altitude by transmitting a frequency-modulated signal and measuring the difference in intermediate frequency extracted from the reflected signal.

Compared to barometric and GPS altimeters, mmWave FMCW radar altimeters have the advantage of being able to provide highly accurate altitude measurements even in adverse weather conditions or in situations where GPS signals may be attenuated. However, their true potential is exercised during aircraft landing. There are minimum altitude requirements for commercial aircraft and UAVs when approaching for landing. The exact minimum altitude varies depending on factors such as the aircraft type, airport procedures, and weather conditions, but in general, commercial aircraft are required to maintain a minimum altitude of 1,000 feet above the ground level (AGL) when approaching for landing. UAV, on the other side see a much relaxed requirement of only 400 feet AGL.

In UAV applications, mmWave FMCW radar altimeters can be used in unison with barometric and GPS altimeters to provide redundancy and increase safety. By using multiple altitude measurement devices, UAV operators can ensure that they have a complete picture of the UAV altitude, and can make informed decisions about how to operate the UAV safely and effectively.

<p align="center">
  <img width="600" height="400" title="Fig.1 Radar Altimeter Operation" src="https://user-images.githubusercontent.com/18481733/236612713-2250efb5-cbb2-46ee-8fae-e028f1231199.png">
</p>

<p align="center"><b>Fig.1 Radar Altimeter Operation</p>

                                            
                          
Overall, mmWave FMCW radar altimeters have proven to be highly effective and reliable for altitude measurement in UAV applications. They can provide highly accurate and real-time altitude information, which is critical for safe and effective UAV operation.
The project aims to develop a functional prototype of a full fledged mmwave Radar Altimeter for use on commercial UAV.
Subsequent sections will cover the operational requirements, development methodology, test and evaluation and eventually declaring the project fit for actual use. Successful culmination of project with desired results will lead to an open resource repository with implementation of open science practices.
# Literature Review
Literature review encompasses exploration of potential use cases of mmWave FMCW Radars for terrain sensing and altitude measurement in UAV applications.
Literature yields tremendous potential of automotive grade commercial off the shelf(COTS) Radar sensors for range estimation.
Famous manufacturers include Texas Instruments,Infineon, Analog Devices, NXP Semiconductors, STMicroelectronics, and Qualcomm.
The main goal of literature review is deliberation of following consideration:
## Operational requirements 
Rationalisation of operational requirements stems from the need to keep them as close to real use cases as possible. Potential use cases are either commercial UAV or commercial aircraft. As highlighted in the previous section, one of the critical requirement is ability of radar sensor to detect the surface of earth from a certain altitude. The maximum value of this altitude defines the range of altimeter. Commercial aircraft in their landing approach can accelerate to velocities as high as 240 Kph. It is at this period in aircraft flight when the requirement of swift altitude update rate is highest. Hence the update rate must be a function of platform velocity. The choice of 50 Hz is motivated by velocities of most commercial UAV and aircraft. The altimeter is being developed to serve multiple roles. Besides the main role, the secondary prospect is ability to detect surface of runway with very fine resolution to report successful touchdown of aircraft on runway. This added functionality shall serve as a backup to "weight on wheels" system in the event of mechanical switch failure. 
One of the most important aspect of careful system engineering is the ability to foresee and orchestrate valuable requirements that not only serve a means to an end but pave way for smooth project execution. This vision can be realised by opting the most optimal design philosophy to lock a waveform as a result of testing and optimisation on a test bench. The development platform chosen for the project provides generous opportunities to tune and test the FMCW waveform for the intended application by virtue of software programmable parameters. Software defined radar approach can lead to quick prototyping, choosing the FMCW waveform parameters and subsequently testing in lab and eventually in the field.

<p align="center">

| Requirement | Value | Priority | Remarks |
| --- | --- | --- | --- |
| Max range | >500ft | Mandatory | Landing profile |
| Range resolution | 10-30cm | Mandatory | Better than 30cm |
| Target update Rate | 50Hz | Mandatory | Platform velocity |
| Weight on wheels feature | Desirable | Low priority | For landing switch |
| Software defined radar | Desirable | Low priority | Test bench |

</p>

<table align="center">
    <thead>
        <tr>
            <th>Requirement</th>
            <th>Value</th>
            <th>Priority</th>
            <th>Remarks</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Max range</td>
            <td>&gt;500ft</td>
            <td>Mandatory</td>
            <td>Landing profile</td>
        </tr>
        <tr>
            <td>Range resolution</td>
            <td>10-30cm</td>
            <td>Mandatory</td>
            <td>Better than 30cm</td>
        </tr>
        <tr>
            <td>Target update Rate</td>
            <td>50Hz</td>
            <td>Mandatory</td>
            <td>Platform velocity</td>
        </tr>
        <tr>
            <td>Weight on wheels feature</td>
            <td>Desirable</td>
            <td>Low priority</td>
            <td>For landing switch</td>
        </tr>
        <tr>
            <td>Software defined radar</td>
            <td>Desirable</td>
            <td>Low priority</td>
            <td>Test bench</td>
        </tr>
    </tbody>
</table>



## Platform Selection
After much deliberation and thought process, Texas Instruments AWR1642 was finalised for its promising specifications and wide operating temperature range. . Product Datasheet of AWR1642 is provided in the repository for reference.
Platform selection is crucial in ensuring that the sensor fulfils the operational requirements whilst providing seamless design philosophy and rich resource and community support. Having previously worked with Texas instruments simplelink radios including CC1310/CC1312, it was safe to consider a device from same manufacturer given the positive learning and collaborative experience on their E2E forum. Besides, the software development kit for both devices uses TI real time operating system and similar coding style in their reference designs. It is imperative at this stage to illustrate the components of a radar of chip sensor like AWR1642.

![image](https://user-images.githubusercontent.com/18481733/236611757-26308b4b-2fc4-4ca3-90bd-5851a6ac2005.png)

 effort has been focused on development and implementation of a cheap, rugged and qualified product. The software programmable parameters offer reduced time to market by reducing development cycle. Besides, radar on chip architecture offers optimised performance in a small footprint. The micro strip patch antennae on the development board have a gain of 10.5 dBi. This multi-antennae solution can be exploited for angle of arrival estimation to achieve better altitude measurements against mountainous terrain.
The following section illustrates the functional block diagram of an FMCW radar . 



## Design philosphy
 

