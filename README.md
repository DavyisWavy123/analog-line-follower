# Analog line follower

Two photoresistors steer a battery-powered robot along black tape on white paper. The circuit makes every steering decision in hardware, without a microcontroller.

[Watch the track tests](https://dcabrera.tech/robot.html#runs) · [Circuit schematic](docs/schematic.png) · [Prototype photo](docs/prototype.webp)

## Steering

Each sensor controls the opposite wheel. An LM339N compares the sensor voltage with an adjustable reference. When the voltage drops below the reference, a pull-up resistor raises the gate voltage on an IRLZ44N MOSFET, switching on a 12 V gearmotor.

| Left sensor | Right sensor | Motor response | Motion |
| --- | --- | --- | --- |
| Black | Black | Both on | Forward |
| Black | White | Right on | Left turn |
| White | Black | Left on | Right turn |
| White | White | Both off | Stop |

## Why we changed the circuit

Our first design used two 2N2222 transistors per motor. We expected the sensors to measure 10 kΩ on white and 200 kΩ on black. On the bench we measured about 12 kΩ and 30 kΩ. With that smaller gap, the motors sometimes kept running on white. Switching to comparators gave us a threshold we could adjust with a shared 10 kΩ potentiometer.

## LTspice results

We modeled one channel at 12 V with an 8.5 V reference, an LM2901 comparator model and a 60 Ω resistive load. The current values below are simulated. The resistor does not capture motor startup or inductive behavior.

| Operating point | Sensor | Gate | Load current |
| --- | ---: | ---: | ---: |
| [White paper](docs/white.png) | 9.68 V | 0.16 V | ≈0 mA |
| [Black tape](docs/black.png) | 7.50 V | 11.45 V | ≈200 mA |

## Track testing

The chassis sometimes cast enough shadow to make white paper look like tape. Adding a white LED beside each sensor seemed to help, though we still had to tune the threshold for classroom lighting. A useful next test would compare runs with the LEDs on and off at a fixed sensor height and threshold.

## Team

CSULB · CECS 311 · Fall 2026

- **David Cabrera** — circuit design, KiCad schematic, LTspice simulation, troubleshooting and documentation.
- **Ruben Quijano** — chassis, assembly and physical testing.
