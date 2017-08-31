# Thermoelectric Cooler (TEC) Driver Output Modification

## Background:
Temperature profile tests were requested after the initial hardware selection and purchase. To meet the new test requirements, the resistive heaters on the UUT fixture required more power - the selected equipment could not meet the fixture temperature ramp rate.

An external amplifier was added to the setup to supply power to the heaters. The heating functionality was tested via a suite of tests - a single unit test is described below.

## Test:
#### What is the amplifier response when the temperature set-point is below the measured value?
* The default controller behavior is to output a negative voltage while heating, and a positive voltage while cooling. 
* Since the heating elements are resistive, both heating and cooling functionality would cause the fixture temperature to rise.
* The desired behavior with the amplifier installed is to have the output disabled while "cooling"

## Assertion:
#### Amplifier output is off when the set-point is below the measured value.

## Test Conditions ("Test Fixture")
1. UUT(s) powered on
1. Fixture at known temperature (Room Temp)
1. Controller and amplifier powered on
1. Controller/amplifier output disabled

## Unit Test
1. Read measured temp
1. Program set point to below measured temp
1. Enable output
1. Measure amplifier output
1. Pass if output is off (0V).