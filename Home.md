# Welcome to the PSCOG wiki

## Abstract

<p align="center">
<img src="https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/%C2%B5Cut.jpg" width="250">
</p>
This project is a lab tool that is to be inserted between a 28V lab power supply and an equipment under test (EUT).
It permits to generate short supply interruptions to assess the behaviour of the EUT:

<p align="center"><img src="https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/PSCOG.png" width="300"></p>

For instance, the Mil-Std-704 standard requires that an airborne equipment shall sustain power supply interruptions up to 50 ms.

The PSCOG (Power Supply Cutoff Generator) permits to generate interruptions from 20ms to 50ms. This range can easily be adapted to other requirements.

The Power Supply interruptions are performed by a regular (electromechanical) relay with a cutoff capability of 16A. The coil of this relay requires 5V voltage and drains 100mA. It is driven by a small signal NPN transistor that is itself commanded by an arduino UNO (the arduino digital outputs cannot supply such a current).

The tuning of the interruption duration is performed by a poty which wiper voltage (0 to 5V) is acquired by an analog input of the arduino.

The power supply interruption is triggered by the operator via a push button.

Last, the arduino is supplied by the 28V input through a linear regulator.

## General schematic
The following illustration depicts the relationchips between the relay, the arduino, the poty, the push button, and the power supply:

<p align="center"><img src="https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/GeneralSchematic.png" width="500"></p>

## The 16A relay with its control transistor

The following Cadsoft Eagle schematic details the cutoff circuitry:

<p align="center"><img src="https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/CutoffRelay.png" width="400"></p>

The transistor base current is limited to 10 mA by a 470 Ohms resistor. Assuming a gain greater than 10 guarantees the transistor saturation.
A freewheel diode is wired in parralel with the relay coil to avoid overvoltage when the current is switched off.

## Arduino power supply

The Vin power input of the arduino requires a 12V voltage. Rather than a regular [LM7812](https://en.wikipedia.org/wiki/78xx), a zener diode plus a ballast NPN transistor are used. This allows input voltages up to 50V where an LM7812 only supports 35V:

<p align="center"><img src="https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/PowerSupply.png" width="250"></p>

Warning: when the relay is activated, the transistor dissipates (28V-16V)*100mA = 1.6W. Such a power cannot be sustained for more than a tenth of second. Do not increase the pulse width to more than half a second, otherwise the transistor will burn.

## Software

The software loop is summarized by the following pseudo-code:

>Start:
>* wait for push button release
>* wait for push button press
>* read the poty position (0..1023)
>* resize the command into (20ms ... 50ms)
>* send the command pulse to the relay with the desired width
>* send a trace to the serial monitor
>* wait 200 ms for debouncing
>* goto start

## Output waveform

The following oscilloscope screen copy depicts the time behavior of the relay.
* The lower blue curve is the command of the relay (pin A0 of the Arduino)
* The upper pink curve is the output of the PSCOG (with a 5V input voltage rather than 28V)

It can be noticed that the delay from relay command up to contact opening is about 3.5 ms. In contrast, the delay between the release of the command and the relay contact closure is longer: about 8.5 ms. This is probably due to the self inductance of the relay associated with the freewheel diode that doesn't dissipate much power.
The global conclusion is that the actual cutoff duration is 5ms longer than the command issued from the Arduino. This supplemental delay is compensated for by the Arduino software.

<p align="center"><img src="https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/MicroCut.png" width="600"></p>