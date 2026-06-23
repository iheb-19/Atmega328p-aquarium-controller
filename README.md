# ATmega328P Aquarium Water Circulation Controller

Embedded C application for the ATmega328P microcontroller that simulates the control logic of a timed aquarium water recirculation system. Developed as part of the Embedded Systems coursework at Università degli Studi di Palermo.

---

## What it does

The system controls a water recirculation pump at four selectable speed modes, each with a different PWM duty cycle and period. A configurable timer determines the total duration of each water exchange cycle. The system runs indefinitely, restarting the cycle every 23 seconds, until manually stopped.

---

## Hardware

| Component | Pin |
|-----------|-----|
| Mode select button (B2) | PD2 |
| Stop button (B4) | PD4 |
| Timer select button (B6) | PD6 |
| Start button (B7) | PD7 |
| Motor simulation LED (L4) | PC4 |
| System running LED (L5) | PC5 |
| Mode indicator LEDs (L0, L1) | PC0, PC1 |
| Timer indicator LED (L2) | PC2 |

---

## Speed modes

| Mode | Period (ms) | Motor ON time (ms) |
|------|-------------|-------------------|
| Slow | 1000 | 100 |
| Medium | 750 | 100 |
| Fast | 500 | 100 |
| Maximum | 500 | 375 |

Mode is displayed via LEDs L0 and L1:
- Slow → L0 off, L1 off
- Medium → L0 on, L1 off
- Fast → L0 off, L1 on
- Maximum → L0 on, L1 on

---

## Timer options

| LED L2 | Duration |
|--------|----------|
| Off | 7 seconds |
| On | 10 seconds |

---

## System states

The firmware implements a **Finite State Machine (FSM)** with three states:

```
MODALITA → (B7 pressed) → START → (cycle complete) → WAIT → (23s elapsed) → START
                                         ↓                        ↓
                                   (B4 x2) → MODALITA      (B4 x2) → MODALITA
```

- **MODALITA**: configuration state — select speed and timer before start
- **START**: active water exchange cycle — motor PWM running, buttons B2/B6 ignored
- **WAIT**: idle between cycles — motor off, system waits 23 seconds before restarting

---

## Key implementation details

- **Timer0** (CTC mode, 5ms tick) — drives PWM logic for motor simulation via software
- **Timer1** (CTC mode, 0.5s tick) — tracks cycle and wait durations
- **PCINT2** pin-change interrupt — handles all button inputs with edge detection
- Button presses during active operation (START/WAIT states) are ignored by design
- Double press of B4 required to stop the system, preventing accidental shutdown

---

## How to build and flash

Requirements: AVR-GCC, AVRDUDE, USBasp or compatible programmer.

```bash
avr-gcc -mmcu=atmega328p -DF_CPU=16000000UL -Os -o aquarium.elf main.c
avr-objcopy -O ihex aquarium.elf aquarium.hex
avrdude -c usbasp -p m328p -U flash:w:aquarium.hex
```

---

## Skills demonstrated

- Embedded C on bare-metal AVR (no Arduino framework)
- Hardware timer configuration (CTC mode, prescaler calculation)
- Interrupt-driven I/O (PCINT, TIMER0_COMPA, TIMER1_COMPA)
- Finite State Machine design
- PWM generation via software timing
- GPIO management (input pull-up, output port manipulation)
