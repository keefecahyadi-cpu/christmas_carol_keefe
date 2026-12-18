# Arduino Christmas Carol Player

An Arduino-based Christmas music player prototype built around an Arduino Uno, a passive buzzer, a 16×2 I2C LCD, three push buttons, and three LEDs.

The project combines simple embedded programming with hands-on circuit assembly. The intended interaction is to use the buttons to navigate a song list and start playback, while the LCD communicates the selected song and the LEDs provide visual feedback.

> **Project status:** The hardware prototype has been assembled. The final integrated controller sketch, verified pin map, and complete end-to-end demonstration still need to be added/checked before this repository should be treated as a fully reproducible build.

## Hardware

| Component | Quantity | Purpose |
|---|---:|---|
| Arduino Uno | 1 | Main microcontroller |
| Passive buzzer | 1 | Plays musical notes using `tone()` |
| 16×2 I2C LCD | 1 | Displays interface text |
| Tactile push buttons | 3 | Previous, next, and play controls |
| LEDs | 3 | Visual feedback |
| 220 Ω resistors | 3 | Current limiting for the LEDs |
| Breadboard and jumper wires | As needed | Prototyping and connections |

## Intended pin map

This is the pin map discussed for the assembled prototype. Confirm it against the final physical build and integrated sketch before relying on it.

| Component | Arduino connection |
|---|---|
| LED 1 anode | D4 |
| LED 2 anode | D3 |
| LED 3 anode | D2 |
| Passive buzzer positive | D7 |
| Previous button signal | D12 |
| Next button signal | D11 |
| Play button signal | D10 |
| LCD SDA | Uno A4 (standard hardware I2C) |
| LCD SCL | Uno A5 (standard hardware I2C) |
| LCD VCC / GND | 5V / GND |

Each LED should have its own 220 Ω series resistor. The buttons can use the Uno's internal pull-ups when configured as `INPUT_PULLUP`; wire each switch between its input pin and GND. Connect all grounds to a common ground.

**I2C note:** On a standard Arduino Uno, hardware I2C is on A4 (SDA) and A5 (SCL). If the LCD is physically connected to other pins, the sketch must use a compatible software-I2C implementation; the usual `Wire`-based `LiquidCrystal_I2C` setup will not remap the hardware I2C pins.

## Repository contents

The `.ino` files in the repository are individual melody sketches. They are useful as standalone buzzer-song examples. The current files define `BUZZERPIN` as D6, so change that definition to D7 when using them with the pin assignment above.

The integrated sketch that combines song selection, the LCD, buttons, and LEDs should be added as a separate clearly named project sketch after it has been tested on the assembled hardware.

## Software

- Arduino IDE
- Arduino C++
- Arduino's built-in `tone()` and `noTone()` functions
- `PROGMEM` for storing melody data in program memory
- I2C LCD library (record the exact library and version used by the final integrated sketch)

## How to reproduce

1. Assemble the circuit using the verified wiring table.
2. Install the exact LCD library required by the integrated sketch.
3. Open the integrated project sketch in Arduino IDE.
4. Select **Arduino Uno** and the correct serial/COM port.
5. Upload the sketch.
6. Test LCD startup, all three buttons, each LED, and buzzer playback individually.
7. Run a complete song-selection and playback test.

## Validation checklist

- [ ] LCD displays readable text after power-up.
- [ ] Previous and next buttons change the selected song once per press.
- [ ] Play button starts the selected song.
- [ ] Buzzer plays the intended melody.
- [ ] LEDs behave as described in the final code.
- [ ] The project works after unplugging and reconnecting USB power.
- [ ] The integrated sketch and a wiring diagram are committed to this repository.
- [ ] Photos and a short demonstration video show the actual finished build.

## Development notes

Keep a short record of problems encountered and how they were diagnosed. Useful examples from this build include breadboard rail continuity, tactile-button orientation, LCD contrast/backlight troubleshooting, I2C pin selection, and checking the buzzer pin definition against the physical wiring. Only describe fixes that were actually tested.

## Attribution

The standalone melody sketches in this repository are based in part on work by [Robson Couto's Arduino Songs](https://github.com/robsoncouto/arduino-songs). Retain the applicable attribution and license notices when modifying or redistributing derived code. The project-specific controller, wiring, photos, and documentation should be identified separately from the upstream melody material.

## Photos and demonstration

Add original photographs of the actual assembled project to `images/`, then embed them here. Do not use stock photos as evidence of the build.

Suggested files:
- `images/finished-build.jpg` — full project
- `images/lcd-closeup.jpg` — readable LCD
- `images/wiring-detail.jpg` — component and wiring detail
- `images/demo.mp4` — short real demonstration (or link to a hosted video)

## License

See [LICENSE](LICENSE). Check the upstream license and preserve required notices for any code derived from other projects.
