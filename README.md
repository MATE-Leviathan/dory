# Dory

I built Dory for NCSSM Morganton Robotics. I got tired of digging through jumper wires and re-soldering every time something came loose, so I put an ESP32-S3 and the connections for power, sensors, lights, and switches on one board. :)

## What’s on the board

- **Control** — The ESP32-S3 supports wireless communication, and you can plug in a USB-C cable to program it or debug the robot.
- **Power** — An XT30 connector takes battery power. The board supplies 5 V and 3.3 V through buck convertors, and you can switch the 5 V output on and off in software.
- **Sensors and accessories** — Two I²C ports handle sensors, with separate connections for a servo, switches, and an external light.
- **Status and debugging** — LEDs show which power rails are on. The ESP32 can also read the battery voltage and sound the onboard buzzer for alerts.

## Board iterations

| Iteration | Front | Back |
| :---: | :---: | :---: |
| 1 | ![Iteration 1 front](images/pcb_snapshots/01_c4fc3139248d_top.png) | ![Iteration 1 back](images/pcb_snapshots/01_c4fc3139248d_bottom.png) |
| 2 | ![Iteration 2 front](images/pcb_snapshots/02_18f012a16e41_top.png) | ![Iteration 2 back](images/pcb_snapshots/02_18f012a16e41_bottom.png) |
| 3 | ![Iteration 3 front](images/pcb_snapshots/03_10dbda34e979_top.png) | ![Iteration 3 back](images/pcb_snapshots/03_10dbda34e979_bottom.png) |
| 4 | ![Iteration 4 front](images/pcb_snapshots/04_e45c2eff223e_top.png) | ![Iteration 4 back](images/pcb_snapshots/04_e45c2eff223e_bottom.png) |
| 5 | ![Iteration 5 front](images/pcb_snapshots/05_4155429ae70b_top.png) | ![Iteration 5 back](images/pcb_snapshots/05_4155429ae70b_bottom.png) |
| 6 | ![Iteration 6 front](images/pcb_snapshots/06_002211cf1252_top.png) | ![Iteration 6 back](images/pcb_snapshots/06_002211cf1252_bottom.png) |

## Schematic

![Dory schematic](images/float_pcb.svg)
