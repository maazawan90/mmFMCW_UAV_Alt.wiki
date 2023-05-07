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
Literature review encompasses exploration of potential use for mmWave FMCW Radars in terrain sensing and altitude measurement on UAV.
Literature yields tremendous potential of automotive grade commercial off the shelf(COTS) Radar sensors for range estimation.
Famous manufacturers include Texas Instruments,Infineon, Analog Devices, NXP Semiconductors, STMicroelectronics, and Qualcomm.
The main goal of literature review is deliberation of following consideration:
## Operational requirements 
Rationalisation of operational requirements stems from the need to keep them as close to expectations of industry users as possible. This potential platforms are commercial aircraft and UAV. As highlighted in the previous section, one of the critical requirement is ability of radar sensor to detect the surface of earth from a certain altitude. The maximum value of this altitude defines the range of altimeter. Commercial aircraft in their landing approach can accelerate to velocities as high as 240 Kph. It is in this phase of aircraft flight, the requirement of fast update rate is critical. Therefore, the update rate is a function of platform velocity. The requirement of 50 Hz for a platform moving at 240kph(66.67m/s) equals a max displacement of 1.33m per next update, which is a reasonable choice. Correlation of operational requirements with waveform parameters are discussed with much detail in subsequent sections. This is a starting point based on velocities of most commercial UAV and aircraft. The altimeter is being developed to serve multiple roles. Besides the main role, the secondary prospect is ability to detect surface of runway with very fine resolution to report touchdown of aircraft on runway. This added functionality shall serve as a backup to "weight on wheels" system in the event of mechanical switch failure. 
One of the most important aspect of careful system engineering is the ability to foresee and orchestrate valuable requirements that not only serve a means to an end but pave way for smooth project execution. This vision can be realised by opting the most optimal design philosophy to lock a waveform as a result of testing and optimisation on a test bench. The development platform chosen for the project provides generous opportunities to tune and test FMCW waveform for the intended application by virtue of software programmable parameters. Software defined approach can lead to quick prototyping,  choosing the right parameters for FMCW waveform and subsequently lab testing followed by field trials. 
A summary of operational requirements is given in the table below:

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

</p>

<p align="center"><b>Table 1 Operational Requirements</p>

## Platform Selection and Specifications

Platform selection is crucial in ensuring that the sensor fulfils the operational requirements whilst providing seamless design philosophy and rich resource and community support. Being versed with Texas instruments Simplelink radios, CC1310 and CC1312, it was imperative to consider a device from same ecosystem. Having rich collaborative experience with experts on E2E forum was another aspect that played an important role in governing the eventual decision. Moreover, the software development kit for both devices uses same TI-RTOS and similar coding flow in their reference designs. 
It is appropriate at this stage to illustrate the components of an FMCW radar on chip system.
Effort was focused on development and implementation of a cheap, rugged and qualified product. The software programmable parameters offer reduced time to market by reducing development cycle. Besides, radar on chip architecture offers optimised performance in a small footprint. The micro strip patch antennae on the development board have a gain of 10.5 dBi. This multi-antennae solution can be exploited for angle of arrival estimation to achieve better altitude measurements against mountainous terrain. More on this in subsequent sections.
After much deliberation and thought process, Texas Instruments AWR1642 was finalised for its promising specifications and wide operating temperature range. Product Datasheet of AWR1642 is provided in the repository for reference.
The specifications of AWR1642,its development board AWR1642BOOST and their impact on operational requirements are elaborated in the following table:

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Maaz/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Maaz/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;}
.xl66
	{font-size:12.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	text-align:center;}
.xl67
	{vertical-align:middle;}
.xl68
	{font-size:14.0pt;
	font-weight:700;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	text-align:center;}
.xl69
	{font-size:14.0pt;
	font-weight:700;}
.xl70
	{font-size:12.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;}
.xl71
	{font-size:12.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl72
	{font-size:12.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;}
.xl73
	{font-size:12.0pt;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	text-align:center;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Section | Subsystem | Description | Specification | Remarks
-- | -- | -- | -- | --
RF | Tx | Transmit chain | 02x transmitter | Programmable number of channels
RF | Rx | Receive chain | 04x receivers | Programmable number of channels
RF | Synthesizer | Bandwidth | 76-81 GHz | Programmable 76-77,77-81GHz
RF | Synthesizer | Chirp Slope | upto 50MHz/US | Programmable, direct impact on range resolution
RF | PA | Power amplifier | 12 dBm | Programmable with 2 dB   steps,     important aspect in radar range equation
RF | LNA | Low noise amplifier | 36dB | Programmable with 2 dB steps
RF | Antenna | Gain | 10.5dBi | Micro-strip patch array
RF | IF-Filter | Intermediate Frequency | 5MHz | Direct impact on max RF Range
Analog | LP-Filter | Low pass filter | 175KHz-5MHz | Software Programmable
Analog | ADC | Sampling rate and type | Complex 6.25MSPS | Complex Baseband architecture
Digital | MSS | Master sub-system | 200MHz Clock | Medium Access Control and software flow
Digital | DSS | Digital sub-system | 600MHz Clock | DSP for radar signal processing and detection algorithms



</body>

</html>



## Design philosphy
 

