# Introduction:
A mmWave FMCW (Frequency Modulated Continuous Wave) radar altimeter is a type of altimeter that uses radar technology to measure altitude. It operates at millimeter wavelengths, typically between 24 GHz and 81 GHz, and uses FMCW radar technology to measure altitude by transmitting a frequency-modulated signal and measuring the difference in intermediate frequency extracted from the reflected signal.

Compared to barometric and GPS altimeters, mmWave FMCW radar altimeters have the advantage of being able to provide highly accurate altitude measurements even in adverse weather conditions or in situations where GPS signals may be attenuated. However, their true potential is exercised during aircraft landing. There are minimum altitude requirements for commercial aircraft and UAVs when approaching for landing. The exact minimum altitude varies depending on factors such as the aircraft type, airport procedures, and weather conditions, but in general, commercial aircraft are required to maintain a minimum altitude of 1,000 feet above the ground level (AGL) when approaching for landing. UAVs, on the other side see a much relaxed requirement of only 400 feet AGL.

In UAV applications, mmWave FMCW radar altimeters can be used in unison with barometric and GPS altimeters to provide redundancy and increased safety. By using multiple altitude measurement devices, UAV operators can ensure that they have a complete picture of the UAV altitude, and can make informed decisions about how to operate the UAV safely and effectively.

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
Rationalisation of operational requirements stems from the need to keep them as close to expectations of industry users as possible with potential platforms being commercial aircraft and UAVs. As highlighted in the previous section, one of the critical requirement is ability of radar sensor to detect the surface of earth from a certain altitude. The maximum value of this altitude defines the range of altimeter. Commercial aircraft in their landing approach can accelerate to velocities as high as 240 Kph. It is in this phase of aircraft flight, the requirement of fast update rate is critical. Therefore, the update rate is a function of platform velocity. The requirement of 50 Hz for a platform moving at 240kph(66.67m/s) equals a max displacement of 1.33m per update, which is a reasonable choice. Correlation of operational requirements with waveform parameters are discussed with much detail in subsequent sections. This is a starting point based on velocities of most commercial UAV and aircraft. The altimeter is being developed to serve multiple roles. Besides the main role, the secondary prospect is ability to detect surface of runway with very fine resolution to report touchdown of aircraft on runway. This added functionality shall serve as a backup to "weight on wheels" system in the event of mechanical switch failure. 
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
            <td>Better than 30cm at the worst</td>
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
Effort was focused on development and implementation of a cheap, rugged and qualified product. The software programmable parameters offer reduced time to market by reducing development cycle. Besides, radar on chip architecture offers optimised performance in a small footprint. The micro strip patch antennae on the development board have a gain of 10.5 dBi. This multi-antennae solution can be exploited for angle of arrival estimation to achieve better altitude measurements in mountainous regions. This aspect shall be discussed with more detail in subsequent sections.
After much deliberation and thought process, Texas Instruments AWR1642 was finalised for its promising specifications and wide operating temperature range. However, it must be noted here that AWR1843 offers better performance in long range applications. Comparative analysis with devices from same and different manufacturers has been deliberately skipped for now. Product Datasheet of AWR1642 is provided in the repository for reference.
The specifications of AWR1642,its development board AWR1642BOOST and succinct remarks are elaborated in the following table:


<head>

</head>

<body link="#0563C1" vlink="#954F72">



Section | Subsystem | Description | Specification | Remarks
-- | -- | -- | -- | --
RF | Tx | Transmit chain | 02 x transmitter | Programmable number of channels
RF | Rx | Receive chain | 04 x receivers | Programmable number of channels
RF | Synthesizer | Bandwidth | 76-81 GHz | Programmable 76-77,77-81 GHz
RF | Synthesizer | Chirp Slope | upto 50MHz/µS | Programmable, direct impact on range resolution
RF | PA | Power amplifier | 12 dBm max | Programmable with 2 dB   steps,     important aspect in radar range equation
RF | LNA | Low noise amplifier | 36 dB max | Programmable with 2 dB steps
RF | Antenna | Gain | 10.5 dBi max |04 x MPA on AWR1642BOOST
RF | Antenna | HPBW-Elevation | 30°  | ------//---------- 
RF | Antenna | HPBW-Horizontal | 60°  | ------//----------
RF | IF-Filter | Intermediate Frequency | 5MHz | Direct impact on max RF Range,higher value implies ability to estimate long ranges
Analog | LP-Filter | Low pass filter | Software Programmable |  Nil
Analog | ADC | Sampling rate and type | Complex 6.25MSPS | Complex Baseband architecture
Digital | MSS | Master sub-system | 200MHz Clock | Controller for MAC and data flow
Digital | DSS | Digital sub-system | 600MHz Clock | C674 DSP for radar signal processing and detection algorithms

</body>

The impact of these specification on the performance of radar altimeter shall be discussed with reasonable detail in design section.

## Design Philosophy
The design philosophy entails the process being adapted to cater the intended operational requirements. Following key aspects will derive the design process:

[RF Front End configuration](https://github.com/maazawan90/mmFMCW_UAV_Alt/wiki/RF-Front-End-Configuration)

[ADC samples acquisition](https://github.com/maazawan90/mmFMCW_UAV_Alt/wiki/ADC-samples-acquisition)

[Fast Fourier Transform](https://github.com/maazawan90/mmFMCW_UAV_Alt/wiki/Fast-Fourier-Transform)

[Object detection](https://github.com/maazawan90/mmFMCW_UAV_Alt/wiki/Object-detection-in-range-bins)

[Range profile and point cloud](https://github.com/maazawan90/mmFMCW_UAV_Alt/wiki/Range-profile-and-point-cloud)

[Waveform test bench](https://github.com/maazawan90/mmFMCW_UAV_Alt/wiki/Waveform-Testbench)

It is recommended that product developers with little background in radar system design may refer the respective resource for thorough understanding.
# Design:
Design of mmwave radar altimeter is centred around orchestrating the FMCW waveform that achieves the desired operation. Choice of millimetre wavelength for the target application indirectly affects the range resolution by virtue of more frequency band available in the mmWave region. The relatively lower frequency bands including but not limited to S-band(2-4GHz) or C-band(4-8GHz) are busy and allocated for dedicated use by competent authorities in respective countries. Federal communications commission is one such authority operating in USA. As mentioned in the device specifications, the operating bandwidth may be chosen from 76 to 77 GHz or 77 to 81 GHz. It is evident that the latter is a better candidate for use since this bandwidth referred to as the chirp bandwidth is inversely proportional to range resolution of an FMCW radar.
The most important objective of radar altimeter design is maximising range and minimising the range resolution. This section will cover the bottlenecks, correlations and the mathematical expressions governing these two design parameters. 
## Radar Cross Section
Radar cross section (RCS) is the measure of an object's ability to reflect electromagnetic waves back to the radar receiver. It plays a key role in ability of a radar to detect a target object. 

<p align="center">
  <img width="400" height="300" title="Fig.2 Illuminated surface area" src="https://user-images.githubusercontent.com/18481733/236699631-ee15947f-aa9d-4e9b-aaf9-857a368cdc32.png">
</p>

<p align="center"><b>Fig.2 Illuminated Surface Area</p>

In this application, target is surface of the earth. Just like any other target, surface of earth has an RCS as well. It is given by the mathematical expression:
RCS= NRCS* area illuminated by radar antenna
where NRCS is the normalised RCS, also referred to as reflectivity index of a surface. It is a function of grazing angle, surface type and operating frequency whilst area illuminated by radar antenna is a function of beam solid angle projection on the surface of ground. High value of half power beam width(HPBW) implies a larger illuminated area and subsequently higher value of RCS. Radiation pattern of AWR1642BOOST shows that HPBW Azimuth=60°(π/3) and HPBW Elevation=30°(π/6). Since the radar antenna is looking straight down, the grazing angle was taken to be 90°. The maximum altitude to measured as given in the operational requirements is 150m(~500ft). Radiation pattern form the microstrip patch antennae can be found in the AWR1642BOOST user guide from the code section of the repository.

<p align="center">
  <img width="600" height="400" title="Fig.3 RCS vs Surface Type" src="https://user-images.githubusercontent.com/18481733/236797566-724c0c9c-0397-4d4b-956a-415a60771837.png">
</p>

<p align="center"><b>Fig.3 RCS vs Surface Type</p>

MATLAB script(clutter.m) can be referred from the the code section. It evaluates RCS values using the above parameters. Fig. 3 shows a comparison of RCS values from different surface types that an aircraft may experience in its landing profile. It can be observed that the dynamic range of values is very high with jagged and uneven surfaces likely to produce very high returns as compared to smooth surfaces. It can be seen in Fig. 4 that the standard deviation of surface height also plays an important role.

<p align="center">
  <img width="600" height="400" title="Fig.4 Standard deviation of surface" src="https://user-images.githubusercontent.com/18481733/236793546-5f4b706b-7cdd-4ab7-a1c2-f45afa3ad9b9.png">
</p>

<p align="center"><b>Fig.4 Standard deviation of surface</p>

## FMCW CHIRP

FMCW CHIRP is the heart of the radar altimeter. CHIRP stands for "Compressed High Intensity Radar Pulse". It is a technique that uses a continuously varying frequency signal "CHIRP" to determine the range of a target. The signal is transmitted and then reflected off the target, and the reflected signal is mixed with the original signal to produce an intermediate frequency signal. Fig.5 shows a time domain representation of an FMCW CHIRP with frequency increasing in time. Ensuing text is a summary apropos basic working principle of an FMCW radar and associated CHIRP parameters. The documents contain detail on velocity and angle of arrival estimation. However, our application is focused on the range estimation aspect only. To cater our specific needs, effort has been made to succinctly put forth the crux of the matter and absolve the reader of complex mathematics and long reading exercises. For more enthusiastic developers, deep insights can be found in TI application notes "The fundamentals of millimetre wave radar sensors" and "Programming Chirp Parameters in TI Radar Devices". A copy of both can be found in this repository for the sake of completeness.

<p align="center">
  <img width="400" height="300" title="Fig.5 FMCW Chirp, Time Domain" src="https://user-images.githubusercontent.com/18481733/237030390-7b8cae15-9f68-4993-8416-f96cc9f99401.png">
</p>

<p align="center"><b>Fig.5 FMCW Chirp, Time Domain</p>

The range of the target can be determined from the time delay between the transmitted and received signals. The range resolution, or the ability to distinguish between two closely spaced targets, is determined by the bandwidth of the chirp signal, where a wider bandwidth provides better range resolution. FMCW waveform design is the process of choosing the right set of parameters that best serve the purpose of fulfilling the operational requirements whilst keeping the hardware and physical limitations in consideration.
<p align="center">
  <img width="600" height="400" title="Fig.6 Typical FMCW Chirp Parameters" src="https://user-images.githubusercontent.com/18481733/237020235-5b60bfda-392a-4d65-b65e-5f804496c32a.png">
</p>

<p align="center"><b>Fig.6 Typical FMCW Chirp Parameters</p>

Understanding the relationships between the FMCW chirp configuration and system performance parameters helps in selecting the right chirp
configurations. TI mmwave radar devices such as the AWR1642 provide great flexibility in configuring chirp parameters and also allow multiple chirp configurations in a single frame. The timing parameters are accurately controlled by the digital timing engine and a built-in radio processor without heavy real-time software interference. Key chirp parameters as highlighted in Fig.5 include frequency slope and ADC sampling time, their product governs the sweep bandwidth also known as the chirp bandwidth. Total chirp time includes the time it takes to start the ADC, actual ADC ON time and idle time before the next chirp cycle is initiated. A longer start time yields better chirp quality since PLL gets more time to settle. 
The basic working principle for target detection as already mentioned is sending an FMCW chirp from the transmitter and mixing it with reflected signal to yield an IF signal. Value of this IF signal is a function of distance of target from the radar. Fig. 7 elaborates generation of IF when FMCW chirp is reflected from a single object. In the event of multiple objects present in the radar field of view,a unique IF value shall be generated from each object, provided each object is separated by a distance greater than the range resolution. 
 
<p align="center">
  <img width="350" height="450" title="Fig.7 IF generation off single target" src="https://user-images.githubusercontent.com/18481733/237038331-300bbb89-d5bb-4f02-b83c-2b54c4885f03.png">
</p>

<p align="center"><b>Fig.7 IF generation off single target</p>
IF signal can be observed as a constant value, imagine a sinusoidal signal in time domain cycling up and down as a tone also referred to as the beat frequency. The IF signal is generated as a result of difference of transmitted and received signal. Fig.7 shows the two signals separated by a duration of τ,where τ is the round trip delay for the signal to travel back and forth between the radar and object with speed of light,c=3x10e8. Using the Newton's 2nd law of motion and half of this duration, range of the object from radar can be estimated. Difference in frequencies can be better understood as difference between the equations of line corresponding to these signals.Using the mathematical equation of a straight line; y=mx+c, equations of both lines and their difference can be estimated. The slope of parallel lines is the same and represented by 'S'.

Considering the transmitted signal starts at time t=0, its equation is given by y₁ = Sx ⇒ y = 0 for x=0, therefore c₁ = 0.

The y-intercept of the received signal is not known, we can use the x-intercept to calculate the value of the y-intercept, c₂. 

Putting y₂=0 in the equation yields c₂ = -Sτ.

Using the value of c₂ to generate the equation of the line, y₂ = Sx + (-Sτ) = Sx - Sτ.

The difference in equations is now given by: y₁-y₂ -  = (Sx)-(Sx - Sτ) =Sτ.

This constant value of IF = Sτ is a function of the slope of the chirp and the round time delay τ. How this IF signal is sampled in analogue and digital sections shall be covered with appropriate detail in subsequent sections.

## Range and Range Resolution
Now that the basic working principle has been illustrated along with need for understanding the FMCW parameters and their correlation with operational requirements, it is imperative that these parameters may be finalised for specific use case. The operational requirements as already elaborated will derive the values of these parameters within the limitations of the device AWR1642. 
Radar altimeters rely on two key metrics for their performance: detection range and range resolution. Detection range refers to the distance over which a radar sensor can detect objects, while range resolution is the ability to distinguish between two closely spaced objects. Achieving the desired performance metrics for a radar altimeter requires careful consideration of the design parameters. In the following section, we will discuss the rationale for selecting the appropriate design parameters to meet the desired performance criteria.
The maximum range depends on bandwidth of IF filter and slope of FMCW chirp. Furthermore, the signal received after reflection from the object should be strong enough to be detected by the receiver. Round trip delay also referred to as time of flight τ for a very distant object is large enough to generate an IF value that cannot be processed by the IF filter. Slope of chirp is the second parameter that governs the maximum range. It is important to note that slope also plays an important role in range resolution because chirp bandwidth is product of its slope and duration. Since the maximum value of IF filter bandwidth is hardware limited and rightfully stretched to device limits, it trickles down to a careful compromise of slope and duration. The mathematical expressions for range and resolution are given by:

$$Range_{\text{max}} = \frac{IF_{\text{max}} \times c}{2 \times S}$$

where IF<sub>max</sub> is maximum IF bandwidth supported by hardware, c is speed of light and S is slope of transmitted signal

$$Resolution  = \frac{c}{2 \times B}$$

where c is speed of light and B is bandwidth of chirp and given by:

$$B  = \text{Chirp duration}\times \text{Chirp slope}$$

For a maximum range and resolution of 150m and 10cm respectively, since the IF bandwidth of 5 MHz as per data sheet of AWR1642, slope must be limited to 5 MHz/µS to keep the range requirement intact. It must be noted here that the required chirp bandwidth of 1.5 GHz is mandatory to achieve the range resolution. The small value of slope must be compensated by a longer duration of chirp. A larger observation window or ADC ON time has benefits in terms of reduced noise floor but at the cost of reduced performance for doppler estimation. The focus of this research has been only on range estimation given its application in altitude measurement so any parameter that may lead to compromise in other aspects of radar sensor have been neglected. Plugging the values of IF, slope and duration yield a maximum range of 150m and 10cm respectively:

$$Range_{\text{max}} = \frac{5 \times 10^6 \times 3 \times 10^8}{2 \times 5 \times 10^{12}}=150 m $$

$$Resolution = \frac{3 \times 10^8}{(2 \times 1.5 \times 10^9)}=10 cm$$

At this stage, it is appropriate to highlight that this value of resolution assumes that frequency resolution of the system is catered in the DSP section. Detailed discussion on frequency resolution and range bins shall be included in DSP section of this research text.

The other aspect associated with achieving the required operational range is ability of a radar receiver to detect a signal reflected from an object of interest against thermal noise and interference. For the sake of keeping the calculation simple and straightforward, noise floor is interchangeably used with thermal noise and any inadvertent or intentional interference has been neglected and kept beyond the scope of this research at this stage in time.  Electromagnetic radiations are subject to free space propagation loss as they traverse through the medium. The returned signal power and associated range can be explained using the radar range equation for a mono-static radar. A mono-static radar has transmit and receive antennas at the same platform. The equation for max range is a rearranged form of radar range equation and is given by:

$$Range_{\text{max}} = \left(\frac{\sigma \times P_{\text{t}} \times G_{\text{t}} \times G_{\text{r}} \times \lambda^2 \times T_{\text{meas}}}{\left(4 \pi\right)^3 \times \text{SNR}_{\text{min}} \times k \times T \times F}\right)^{\frac{1}{4}}$$

Radar receiver sensitivity is the threshold of a radar system to detect weak signals. In practical systems, the reflected signal from an object should be strong enough compared to the noise floor for accurate detection. Integrating chirps in a frame to increase the observation window averages out thermal noise due to its random nature, leading to an improved signal-to-noise ratio (SNR). T<sub>meas</sub> is product of number of chirps and duration of single chirp. Observation window has direct implications on signal processing metrics. FFT and DSP algorithms are performed frame by frame and an update rate requirement of 50 Hz demands complete process from signal transmission to point cloud generation and data parsing be complete in 20ms. As a starting scenario of single Tx and Rx antenna, number of chirps is kept at a moderate value of 16. This value may be subject to revision after carefully observing the performance metrics of DSP chain in the presence of multiple transmit and receive antennas. We now proceed with calculation of minimum value of SNR as an arithmetic difference of signal power and noise power using the radar range equation with following parameters:

G<sub>t</sub>=G<sub>r</sub>=10.5dBi for a monostatic radar(AWR1642BOOST Development Kit)

λ=3.81mm, Wavelength for a frequency of 78.5GHz, the upper limit of operating range(77-78.5GHz) with chirp bandwidth of 1.5GHz

σ=1093m<sup>2</sup>, RCS of the farm surface is from the respective graph in the RCS section

F=15dB, Noise Figure of receive chain(Datasheet of AWR1642)

k=1.380649 x 10<sup>-23</sup> J/K, Boltzmann’s constant

T=333K(60°C), maximum expected value of temperature in kelvin

T<sub>meas</sub>= number of chirps x chirp duration= 16x300μs=4.8ms

The received power and noise power are calculated to be -104.9887 dBm and -135.1871 dBm respectively with an SNR of 30.1984 dB. MATLAB script(Range_Resolution.m) containing all requisite calculations can be found in the code section of repository. 
Texas instruments recommends an SNR value of 15-20dB for accurate target detection on its radar sensors. It is assumed that this recommendation stems from extensive testing performed by their application engineers on their radar sensors for an acceptable limit of PFA(probability of false alarm). Radar range calculations were performed with this threshold in consideration and it was ensured that SNR remains above this limit at all times.

## ADC Sampling and Data Acquisition 
ADC section is the second stage in the receive chain of AWR1642 FMCW radar sensor. The IF signal in time domain is a combination of beat frequencies with each corresponding to a unique object separated by distance of more than range resolution which in this case is 10cm.This IF signal through a mixer is   shifted to a lower frequency range that can be more easily processed. This IF is digitised at a software defined sampling rate and samples are stored in level 3 RAM for further signal processing. Digital signal processing section will entail detailed discussion on how these samples are stored in ram, transferred to level 2 RAM for FFT and subsequent object detection algorithms. This section is focused on the complex ADC architecture,its comparison with real ADC followed by its inherent benefits and application in this use case. 

![image](https://github.com/maazawan90/mmFMCW_UAV_Alt/assets/18481733/5cca3f02-fd3c-4340-82e5-cfe7d347496e)
<p align="center"><b>Fig.8 Real vs Complex ADC</p>
The purpose of this comparison is to apprise the developers with an overview of both systems and rationale of choosing one over the other. Fig.8 shows a signal being transmitted over the air and the reflected signal is mixed with the instantaneous LO signal after its time of flight. This time is the round-trip delay between the radar and target object as already explained in previous section. Bear in mind that carrier frequency of received signal will always be lagging the current carrier frequency by a factor of slope of chirp times the time of flight. The difference of these two signals can be extracted using a mixer. The difference between real only and complex base band architecture lies in the process of how this mixing takes place. Let rx(t) be received signal and it is being multiplied with instantaneous LO, tx(t) with frequency f<sub>t</sub>, the mathematical expression for the product if(t) of these signals can be given by: 

if(t)=rx(t).tx(t)

For a real baseband architecture, the rx(t).tx(t)=cos(2π*f<sub>r</sub>t).cos(2π*f<sub>t</sub>t)

using the trignometric identity cos(a).cos(b) = 0.5[cos(a+b) + cos(a-b)]

rx(t).tx(t)=0.5[cos{2π*(f<sub>r</sub>+f<sub>t</sub>)t}+cos{2π*(f<sub>r</sub>-f<sub>t</sub>)t}]

By, filtering out the high frequency component, f<sub>r</sub>+f<sub>t</sub>, the remaining expression contains the difference of carrier frequencies which can be used to estimate the range of target object. But, it must be observed here that this architecture provides no information on the phase of the f<sub>r</sub>+f<sub>t</sub> component and hence cannot be used for doppler estimation. Since, this application of altitude measurement requires only range estimation, there is no requirement of phase information. However, accurate range estimation is a must for "weight on wheels" backup application. Zoom-FFT is one such algorithm that utilises phase information to enhance the range resolution within a given frequency step. To cater for this need and future enhancements, it is imperative to proceed with complex baseband architecture. 

Complex ADC architecture can realised as two parallel converters as shown in Fig.8. The first converter is designed to sample the in phase component, I of incoming IF signal and the other samples the quadrature component, Q having phase difference of 90° with the in phase component. It must be understood here that this complex base band architecture enables amplitude and phase information to be extracted with the use of complex samples of the form, I+jQ.
These complex samples absolve the requirement of sampling at Nyquist rate and the IF signal can be sampled at a minimum of IF/0.9 samples per second without losing any useful information in terms of frequency components. This correction of 0.9 is recommended by manufacturer in application report title "Programming Chirp Parameters in TI Radar Devices". Detailed discussion on complex base band architecture can be found in white paper titled "Using a complex-baseband architecture in FMCW radar systems" by Texas Instruments. 

Now, tx(t) is a phasor of form e<sup>j2πf<sub>c</sub>t</sup> which is equivalent to sinusoidal expression cos(2πf<sub>c</sub>t)+jsin(2πf<sub>c</sub>t) 

rx(t).tx(t)=cos(2π*f<sub>r</sub>t).e<sup>j2πf<sub>c</sub>t</sup>

rx(t).tx(t)=cos(2π*f<sub>r</sub>t).{cos(2πf<sub>c</sub>t)+jsin(2πf<sub>c</sub>t)}

rx(t).tx(t) = cos(2πf<sub>r</sub>t).cos(2πf<sub>c</sub>t) + cos(2πf<sub>r</sub>t).jsin(2πf<sub>c</sub>t)

rx(t).tx(t) = 0.5[cos(2π(f<sub>r</sub>-f<sub>c</sub>)t) + cos(2π(f<sub>r</sub>+f<sub>c</sub>)t)] + j0.5[sin(2π(f<sub>r</sub>+f<sub>c</sub>)t) - sin(2π(f<sub>r</sub>-f<sub>c</sub>)t)]

using trigonometric identities cos(a).cos(b) = 0.5[cos(a+b) + cos(a-b)] and cos(a).sin(b) = 0.5 * [sin(a+b) - sin(a-b)] and eliminating the high
frequency components due to f<sub>c</sub>+f<sub>r</sub>

rx(t).tx(t)=0.5[cos{2π(f<sub>r</sub>-f<sub>c</sub>)t}-sin{2π(f<sub>r</sub>-f<sub>c</sub>)t}]

where the real part of the product is I(t), the inphase component and the imaginary part, Q(t) is the quadrature component and are expressed as:

I(t) = 0.5[cos{2π(f<sub>r</sub>-f<sub>c</sub>)t] 

Q(t) = -0.5[sin{2π(f<sub>r</sub>-f<sub>c</sub>)t] 

MATLAB script "Complex_Baseband_Architecture.m" provided in code section, demonstrates the generation of I and Q components in time domain and takes Fast Fourier Transform of complex numbers of the form I+jQ. The absolute values of these numbers yield magnitude of the frequency components present in the signal. Complex base band in radar systems allows to obtain both amplitude and phase information of the received signal.
The image band noise is a challenge in practical mixers. This image band noise can cause noise in the in band region leading to degradation of the radar system performance causing false alarms and reduced target detection.By using a complex baseband architecture, it is possible to filter out the image band noise that arises from the frequency mixing process. This is because the image frequency component of the signal will be shifted to a negative frequency in the complex baseband signal, which can then be filtered out using a low-pass filter.It is possible to separate the I and Q components of the signal and filter out unwanted noise before reconstructing the original signal. This lead to an improved noise figure of receive chain and better performance of the radar sensor. 
## ADC and FFT
The scope of this section is limited to only its contribution in the design process and implementation/performance details have been left for the later part of this research text. As discussed in the expression of range resolution as a function of chirp bandwidth, the value of 10cm did assume that frequency resolution is catered in the DSP section. It is now appropriate at this stage that after the IF generation, ADC sampling rate, sample resolution and number of samples along with their impact on radar performance are discussed. 
ADC (Analog-to-Digital Converter) sampling is the process of converting an analog signal into a digital signal by taking discrete samples of the input signal at regular intervals. The sampling rate, which is typically measured in samples per second (SPS) or hertz (Hz), determines how frequently the ADC takes samples of the input signal.

The sampling process involves quantizing the amplitude of the analog signal at each sample point, which is determined by the sample resolution of the ADC. The higher the bit resolution, larger the sample size , the more accurately it can represent the analog signal provided the sampling rate is fast enough to cater for all available frequency components in the input signal. The relaxed Nyquist criteria has already been discussed in complex baseband section. Given the IF bandwidth of 5MHz and recommended sampling rate of IF/0.9, the sampling rate(F<sub>s</sub>) should be 5.5 Mega samples per second(MSPS) to ensure no loss of information in the signal. Number of  ADC samples in time domain corresponds to FFT order(N) in frequency domain.The FFT algorithm divides the frequency spectrum into a number of frequency bins, each representing a specific range of frequencies. The number of frequency bins is equal to the length of the FFT, and is typically a power of two. The frequency resolution of the radar system is determined by the spacing between these frequency bins, which is equal to the sampling frequency divided by the FFT order. The mathematical expression for frequency resolution Δf is given by:
$$\Delta f = \frac{F_s}{N} = \frac{5.5 \times 10^6}{1024} = 5.371 \ \text{KHz}$$
After the FFT processing, the frequency components are placed in respective frequency bins with each bin exhibiting a magnitude of component present inside it. Smaller the value of Δf, better the ability of radar to distinguish between two unique closely spaced frequency components in a signal. This ability directly corresponds to the range resolution since each target object is essentially an IF beat or tone in the frequency domain. The range resolution ΔR is terms of frequency resolution and chirp slope of 5MHz/μs is given by
 
$$\Delta R = \frac{\Delta f \times c}{2 \times \text{Chirp Slope}} = 16.11 \text{cm}$$

This equation assumes that chirp duration is long enough to achieve the max range required and corresponding chirp bandwidth value can achieve a range resolution of better than 16.11cm. This assumption bridges the two related mathematical interpretations of range resolution and both must augment each other to achieve the desired performance. As already calculated, the range resolution corresponding to a chirp bandwidth of 1.5GHz is 10cm, therefore the assumption is valid. 
 
Besides, the range resolution also has a simpler formula as a function of maximum range of the radar and number of range bins. This definition can be better understood after a brief overview on symmetry of FFT.


