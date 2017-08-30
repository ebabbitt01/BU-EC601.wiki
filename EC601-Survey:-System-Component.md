# Thermal Controller Selection, Test, and Modification

## Background
The selected thermal controller arrangement was not adequate to meet requirements. The UUT Fixture heating elements required more power to:
1. Maintain the fixture temperature set-point through environmental changes in room temperature.
1. Meet thermal ramp rate.

## Options
Two 40 Watt thermal controllers and a 225 Watt were initially selected.  One 40W controller controlled resistive heating elements, the second 40W controller controlled a thermoelectric cooler (TEC) assembly, and the 225W controller controlled a second TEC assembly. The wattage of the controllers was selected based on the number of rate table slip rings available for each driver - the slip rings are rated for 2A maximum.

The following options were considered:
1. Purchase a higher wattage controller for the resistive heaters.
1. Replace the 40W resistive heater controller with the 225W controller.
1. Amplify the existing controller output.
1. Modify the fixture heaters

## Pros and Cons
#### Purchase a Higher Wattage Controller
##### Pros
* Fast
##### Cons
* Price - generally price increases with wattage
* Current stock of 40W controllers

#### Replace 40W Controller with 225W Controller
##### Pros
* Fast
* No additional purchases required
* Minimal modifications to existing TE
* Existing stock could be utilized
##### Cons
* Sacrifice control of TEC assembly
* Modifications required to 225W output for use with heater (Non-COTS)
* Extensive reliability testing required

#### Amplify Output
##### Pros
* Relatively cost effective
* COTS solutions available
* Minimal modifications to existing TE
##### Cons
* Additional equipment to purchase
* Space constraints in TE chassis
* Loss of controller output monitoring capability

#### Modify Fixture Heaters
##### Pros
* Redesign could lead to future cost savings
* Potentially 
##### Cons
* Fixtures were legacy equipment, multiple fielded units would require re-work
* Generally, heater power requirements fixed for fixture
* Extensive reliability and qualification testing required

## Selected Solution - External Controller Output Amplifier
A voltage-programmable, high-current power supply was selected as an amplifier. The power supply was selected to have an current rating to at least meet the limit imposed by the slip rings. 

A dummy load was connected across the controller output, and the voltage drop across the load was used as the programmable voltage input to the amplifier/power supply.  The current limit of the controller was adjusted so as not exceed the programmable voltage range of the amplifier.

## Testing
The implemented solution was tested against the TE requirements. Temperature stability, maximum current, heating/cooling cycles, etc. were tested.  The thermal ramp profile was specifically tested.

See: [Thermal Controller Mod Unit Testing](https://github.com/ebabbitt01/BU-EC601/wiki/EC601-Survey:-Unit-Test)