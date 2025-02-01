
# CMOS Temperature Sensor Design in 180nm 
This project focuses on designing a high-precision CMOS temperature sensor for IOT system. The sensor incorporates a Bandgap Reference (BGR) circuit with high-order curvature correction and a 10-bit SAR ADC to convert into digital bits. We are targeting to work with temperature -40°C to 125°C with an accuracy of 0.2 degree Celsius. Major blocks of temperature sensor are temperature sensing stage(BGR),amplifier stage , SAR ADC.

## [1]Self biased BGR with startup circuit in 180nm spectra 
###  BGR Circuit Design
![teck](https://github.com/user-attachments/assets/121dd9f8-0c05-43f8-a81c-002fd428cbea)

### Results 
###  PLOT 1 : VPTAT V/S Temp(Celsius)across process corners(tt,ff,ss):                               
![te2](https://github.com/user-attachments/assets/d3c90ef4-8446-48e5-aeff-98d56a3da0f9)    
### PLOT 2 :Startup Circuit
![te1](https://github.com/user-attachments/assets/ce122eea-2f77-41ea-a092-bd3125d11289)

## [2]SAR ADC :Used as counter .It provides a 10 bit digital output that is directly proportional to the temperature.
### This architecture of ADC was chosen as it has low power consumption and compact size.
![adc_sar](https://github.com/user-attachments/assets/45fab4c2-2e99-4c8a-a1dd-7874cc4cf7a9)

• The design and simulation comparator.
1)Comparator: Temperature change is a slow process. Requires a comparator that has low
offset, has good DC gain, and robust in performance across temperature.
![comp](https://github.com/user-attachments/assets/c001419d-013b-490c-8252-da037cffa242)

• The design and simulation of a 10-bit digital to analog converter (DAC).
2)DAC: The DAC is designed as a simple R2-R network as we get good linearity, high accuracy. Inputs are taken from the 10-bit register. These inputs are used to select whether bits
in the DAC are set to Vdd or ground. For the DAC, R =100kΩ. The schematic design is
shown below.
![10_bitdac](https://github.com/user-attachments/assets/e1f999cb-3b60-4c60-9353-d8dc3eba5923)




