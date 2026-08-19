# Alarm System (HCS12)

Embedded alarm simulation on the **MC9S12DG256** (CodeWarrior / HCS12). Timer interrupts drive the keypad scan, 7-segment refresh, delays, and siren waveform so the firmware stays responsive without busy-wait polling.

## What it does

- Keypad entry, armed/disarmed states, LCD + 7-segment feedback
- Siren output via timer interrupts (PC speaker)
- Temperature threshold triggers alarm (`HIGH_TEMP` in `alarm.h`)

## Main modules

| Module | Role |
| --- | --- |
| `keyPad.c` | Matrix keypad scan (interrupt-driven) |
| `SegDisp.c` | 7-segment display refresh |
| `siren.c` | Waveform / tone generation |
| `delay.c` | Non-blocking delays via timer ISRs |
| `armed.c` / `alarm.c` | State machine for arm / alarm |
| `lcdDisp.c` | LCD status messages |

See `interrupt_notes` for timer register notes (TIOS, TIE, TSCR, output-compare setup).

## Build & flash

Open `Lab4.mcp` in CodeWarrior, build, and load `HCS12_Serial_Monitor.abs.s19` to the target board.

## Documentation

Full lab write-up: [`Deep Undertsanding and Report.pdf`](Deep%20Undertsanding%20and%20Report.pdf)

## Contributors

- [@fareiscanoe1](https://github.com/fareiscanoe1) — original lab implementation and report
- [@Dipxk](https://github.com/Dipxk) (Dipak Kumar) — README, module overview, and interrupt architecture notes
