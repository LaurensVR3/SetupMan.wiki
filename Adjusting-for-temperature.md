# Adjusting for temperature

Made a setup at 20 °C and racing at 30 °C tonight? **More → Adjust for another temperature** on a setup proposes the tyre pressure and brake duct changes, based on how **you** changed them before.

![Adjust for another temperature](images/dlg-temperature.jpg)

1. Enter the air and track temperature as the game shows them.
2. **Show changes** lists the proposed changes and what they are based on (which of your setups, how much per degree).
3. Nothing is saved unless you choose to. The result is a **new setup**, with the new temperature in its name.

## Where the numbers come from

SetupMan doesn't invent physics. It looks at your own setups of that car with a temperature in their name, finds pairs that are variants of each other, and copies how you changed the four tyre pressures and the two brake ducts per degree of track temperature.

- No temperature in the setup's name: it asks for one.
- No usable pairs: it explains why it can't propose anything.

The details: [Calculations: temperature adjustment](Calc-Temperature-adjustment).

## Also useful

[Race prep](Race-prep) shows a quick pressure hint for every setup with an air temperature in its name, using the rule of thumb −0.1 psi per °C warmer air.
