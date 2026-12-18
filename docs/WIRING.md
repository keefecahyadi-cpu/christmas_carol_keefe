# Wiring Reference

This document records the intended wiring for the assembled Arduino Christmas Carol Player prototype. Verify it against the final circuit before publishing it as a confirmed build guide.

## Pin assignment

| Component | Connection | Uno pin |
|---|---|---|
| LED 1 | Anode (+) | D4 |
| LED 2 | Anode (+) | D3 |
| LED 3 | Anode (+) | D2 |
| Passive buzzer | Positive (+) | D7 |
| Previous button | Signal | D12 |
| Next button | Signal | D11 |
| Play button | Signal | D10 |
| I2C LCD | SDA | A4 |
| I2C LCD | SCL | A5 |
| I2C LCD | VCC | 5V |
| I2C LCD | GND | GND |

## LEDs

- Connect each LED anode (long leg) to its assigned digital pin.
- Connect each LED cathode (short leg) through its own 220 Ω resistor to GND.
- Do not use one resistor shared by all three LEDs.

## Buttons

- Put each 4-leg tactile button across the breadboard's center trench.
- Connect one electrically common side to its assigned input pin.
- Connect the opposite side to GND.
- Configure the pins as `INPUT_PULLUP` in the sketch; no external pull-up resistor is required.

With `INPUT_PULLUP`, an unpressed button reads HIGH and a pressed button reads LOW.

## Passive buzzer

- Positive terminal to D7.
- Negative terminal to GND.
- Confirm the buzzer's current requirements and the appropriate drive arrangement from its datasheet. Do not assume the LED's 220 Ω resistor is automatically the correct buzzer resistor.

## Shared ground

Connect one Arduino GND pin to the breadboard's negative rail. Connect the LED resistor returns, button ground connections, and buzzer negative terminal to the same electrically continuous ground rail. Check for split breadboard rails.

## LCD I2C warning

A standard Arduino Uno uses A4 for SDA and A5 for SCL with the `Wire` library and typical `LiquidCrystal_I2C` libraries. D5/D6 are not the Uno's hardware I2C pins. If using D5/D6, the code must explicitly implement compatible software I2C.

## Important repository mismatch

The existing standalone melody sketches currently declare `#define BUZZERPIN 6`. The physical prototype plan in this document uses D7. Update the sketch definition to D7 when using those melody files with this build, or deliberately change the physical wiring and document that choice consistently.
