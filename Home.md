# Welcome to the PSCOG wiki

## Abstract

This project is a lab tool that is to be inserted between a 28V lab power supply and an equipment under test (EUT).
It permits to generate short supply interruptions to assess the behaviour of the EUT:
![PSCOG](https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/PSCOG.png)
For instance, Mil-Std-704 requires that an airborne equipment shall sustain power supply interruptions up to 50 ms.

The PSCOG (Power Supply Cutoff Generator) permits to generate interruptions from 20ms to 50ms. This range can easily be adapted to other requirements.

The Power Supply interruptions are performed by a regular (electromechanical) relay with a cutoff capability of 16A. The coil of this relay requires 5V voltage and drains 100mA. It is driven by a small signal NPN transistor that is itself commanded by an arduino UNO (the arduino digital outputs cannot supply such a current).
The tuning of the interruption duration is performed by a poty which wiper voltage (0 to 5V) is acquired by an analog input of the arduino.

Last, the arduino is supplied by the 28V input through a linear regulator.

## general schematic

![general schematic](https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/GeneralSchematic.png)

![Cutoff relay](https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/CutoffRelay.png)

![Power Supply](https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/PowerSupply.png)

![Oscillogram](https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/MicroCut.png)
![general schematic](https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/GeneralSchematic.png)

![Cutoff relay](https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/CutoffRelay.png)

![Power Supply](https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/PowerSupply.png)

![Oscillogram](https://raw.githubusercontent.com/Art-ut-Kia/PSCOG/master/WikiIllustrations/MicroCut.png)