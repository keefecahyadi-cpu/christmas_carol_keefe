# Development Log

Use this file to record the actual engineering process. Replace prompts with what happened; do not claim tests or fixes that were not performed.

## Project objective

Build an Arduino Uno-based Christmas music player with a passive buzzer, a 16×2 I2C LCD, three push buttons, and three LEDs.

## Design decisions

- Controller: Arduino Uno
- Sound output: passive buzzer using note frequencies
- Display: 16×2 I2C LCD
- Inputs: previous, next, and play buttons
- Visual outputs: three LEDs
- LED current-limiting resistors: 220 Ω each
- Planned pin map: see [WIRING.md](WIRING.md)

## Build and troubleshooting record

### Breadboard and power rails

- **Symptom:** [Describe what happened.]
- **Diagnosis:** [What did you inspect or measure?]
- **Fix:** [What did you change?]
- **Verification:** [How did you confirm the fix?]

### Push buttons

- **Symptom:** [Describe what happened.]
- **Diagnosis:** [Check tactile-switch leg pairs and breadboard center gap.]
- **Fix:** [Record the actual change.]
- **Verification:** [Record the button test.]

### LCD

- **Symptom:** [Describe whether the backlight, contrast, and text worked.]
- **Diagnosis:** [Record I2C address, wiring, contrast adjustment, and library.]
- **Fix:** [Record the actual change.]
- **Verification:** [Record what text appeared and after which test.]

### Buzzer

- **Symptom:** [Describe what happened.]
- **Diagnosis:** [Check polarity, ground, pin definition, and note playback.]
- **Fix:** [Record the actual change.]
- **Verification:** [Record which test melody played.]

## Final validation

- [ ] LCD startup and readable text
- [ ] Previous button
- [ ] Next button
- [ ] Play button
- [ ] LED outputs
- [ ] Buzzer output
- [ ] Full song-selection and playback flow
- [ ] Power-cycle test

## Lessons learned

1. [What did you learn about breadboard connectivity?]
2. [What did you learn about digital inputs and pull-up resistors?]
3. [What did you learn about I2C and LCD troubleshooting?]
4. [What would you redesign in a second version?]

## Future improvements

- [Add only improvements you genuinely plan to attempt.]
