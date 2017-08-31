# Thermoelectric Cooler (TEC) Driver Output Modification

## Background:
Temperature profile tests were requested after the initial hardware selection and purchase. To meet the new test requirements, the resistive heaters on the UUT fixture required more power - the selected equipment could not meet the power requirements to rapidly increase the temperature.

An external amplifier was added to the setup to supply power to the heaters. The heating functionality was tested via a suite of tests - a single unit test is described below.

## Test:
What is the amplifier response when the temperature set-point is below the measured value?

## Assertion:
Amplifier output is off when the set-point is below the measured value.

## Test Conditions ("Test Fixture")