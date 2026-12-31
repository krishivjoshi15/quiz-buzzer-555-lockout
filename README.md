# Four-Team Quiz Buzzer with Lockout (555 Timers)

A quiz buzzer for four teams. Whoever presses first gets their LED on, and the other buttons stop working until the host hits reset. No microcontroller, no code.

Made for our Digital Circuits Lab at PDEU, under the guidance of Dr. Arpan Desai.

![Circuit diagram](circuit-diagram.png)
![Breadboard](breadboard.jpeg)

## How it works

- Each team has its own 555 timer wired as a latch. Pin 6 is grounded, so once the output goes high it stays high.
- All four outputs connect through diodes to one shared line, called the Status rail.
- Every team button pulls its timer's trigger pin down to that rail.
- While the rail is low, a press works. Once one team gets in, the rail goes high and other presses do nothing.
- The reset button pulls pin 4 of all four timers low and clears the round.

## Components

| Part | Qty | Use |
|---|---|---|
| 555 timer IC | 4 | One latch per team |
| Push button | 5 | Four teams and one reset |
| 10 kΩ resistor | 4 | Trigger pull-ups |
| 220 Ω resistor | 5 | LED current limiting |
| 1 kΩ resistor | 2 | Reset pull-up and Status rail pull-down |
| Signal diode | 4 | Connect outputs to the Status rail |
| LED | 4 | Team indicators |
| RGB LED | 1 | Status indicator |
| 9 V battery | 1 | Power |

**Note:** with 220 Ω, the team LED current is estimated at 24 to 32 mA, above the usual 20 mA rating. Use 470 Ω or check the current before running it for long.

## Limitations

- Supports four teams.
- Two presses within a few microseconds of each other could both latch.
- No sound or score keeping.

## Possible additions

- A buzzer on the Status rail
- Score counters with seven-segment displays
- A PCB version

## Team

- Krishiv Joshi
- Dev Vaishnani
- Himesh Chauhan
