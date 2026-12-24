[← RTK Easy](../README.md)

# RTK Easy wheel controllers

Two wheel controllers for skid-steer rovers (4 driven wheels, or 2 driven wheels + a caster).
Both are small boards with an **ATmega328P** that sit on top of a standard motor driver, run the
**same control principle** (command → target speed → PI → PWM, every 25 ms) and take **the same
serial commands** at 115200 baud. They plug into the RTK Easy autopilot (ESP32) without any
change on the autopilot side – choose the one that fits your motors.

| | **BLDC controller** | **Brushed (DC) controller** |
|---|---|---|
| Motors | BLDC hub motors with Hall sensors (hoverboard wheels) | brushed DC gear motors |
| Power stage | 2 × ZS-X11H BLDC driver | L298N dual H-bridge |
| Battery | 15–50 V (ZS-X11H drivers are rated up to 64 V) | the L298N's motor supply range |
| Speed feedback | Hall sensors – steps counted in the driving direction | back-EMF, measured in a short PWM-off gap |
| Regulation | PI per wheel, soft start, acceleration ramp | PI per wheel, soft start, acceleration ramp |
| Calibration | once, wheels lifted (`[CAL]`) | once, wheels lifted (`[CAL]` or the CAL input) |
| Direction change | brake until the wheel stands, then start | brake until the wheel stands, then start |
| Battery reading | yes, `[BAT]` | yes, `[BAT]` |
| Safety | watchdog 0.5 s | watchdog 0.5 s |
| Firmware | V6.4 | V6.4 |

Both controllers hold the wheel speed under load and start smoothly from standstill: the PWM
rises slowly until the wheel really turns, the surplus needed to break away is dropped, and the
speed then follows a ramp (0 → 50 % in 1 s). A wheel that is held still goes back to the slow
start, so it does not jump when released.

---

## BLDC controller

[![BLDC rover on the lawn](media/bldc_controller.jpg)](media/bldc_controller.mp4)

*Rover with hoverboard BLDC wheels on grass; at the end the controllers in the case. Click the
picture for the video (14 s).*

<p>
  <img src="media/bldc_board_top.jpg" width="32%" alt="ZS-X11H Dual Controller Board, top view">
  <img src="media/bldc_board_with_drivers.jpg" width="32%" alt="Controller board and the two ZS-X11H drivers">
  <img src="media/bldc_board_assembled.jpg" width="32%" alt="Controller board mounted on the drivers">
</p>

*ZS-X11H Dual Controller Board – top view, with the two ZS-X11H drivers, and mounted on them.*

**What it does**

- Measures the speed of each wheel from its three Hall sensors. Only steps in the driving
  direction count: a wheel that only rocks back and forth reads 0 and gets more power, as under
  load.
- The calibration finds each motor's top speed, its lowest stable speed and the Hall direction
  by itself – the Hall wires do not have to be in a particular order.
- Commands 1..100 % map from the lowest stable speed to 93 % of the top speed; the rest is
  headroom for the PI under load. Hall sensors read low speeds well, so the rover can crawl.
- Stop and direction change use the drivers' brake input.
- Hall pulse outputs (P1 / P2) for an external counter, if needed.

**Connections**

![Connection overview](media/bldc_wiring.jpg)

| Connector | To |
|---|---|
| HALL_LEFT / HALL_RIGHT | Hall sensors of the left / right wheel (H1 H2 H3) |
| HALL_PWR | +5 V / GND for the Hall sensors of both wheels |
| PULSE | Hall pulse outputs P1 / P2 (optional) |
| COM | autopilot: GND, TX, RX |
| ZS-X11H drivers | motor phases U V W and the battery go to the drivers |

**Installed**

<img src="media/bldc_rover_install.jpg" width="45%" alt="BLDC controllers installed in the rover">

---

## Brushed (DC) controller

[![Brushed-motor rover driving to GPS points 1–4](media/brushed_controller.jpg)](media/brushed_controller.mp4)

*Rover with brushed DC gear motors driving by RTK GPS to the marked points 1 → 2 → 3 → 4
(3× speed). Click the picture for the video (14 s).*

<p>
  <img src="media/brushed_board_top.jpg" width="32%" alt="L298N Controller board, top view">
  <img src="media/brushed_board_with_l298n.jpg" width="32%" alt="Controller board next to the L298N driver">
  <img src="media/brushed_board_assembled.jpg" width="32%" alt="Controller board mounted on the L298N driver">
</p>

*L298N Controller board – top view, next to the L298N driver, and mounted on it.*

**What it does**

- Measures each motor's back-EMF (its speed) in a short gap with the power off, and keeps it at
  the target with a PI loop – the wheel holds its speed on grass and on slopes.
- The calibration finds each motor's top speed and lowest stable speed; commands 1..100 % map
  from that lowest speed to 93 % of the top speed.
- Direction change while the wheel turns: the motor is braked until it stands, then starts
  normally – no reverse-current plugging of the gearbox.
- Status LED: on = ready, slow blink = calibration needed, fast blink = calibrating.

**Connections**

| Connector | To |
|---|---|
| UART | autopilot: RX, TX, GND |
| +12V / GND / +5V | supply from the L298N board |
| LEFT MOTOR / RIGHT MOTOR | motor outputs of the L298N |

**Installed**

<img src="media/brushed_rover_install.jpg" width="45%" alt="Brushed controller installed in the rover">

---

## Calibration – once, wheels lifted

1. Lift the rover so all driven wheels turn freely.
2. On the autopilot page: *Settings → Wheels → Calibrate* (sends `[CAL]`). On the brushed
   controller a button on the CAL input does the same.
3. Each motor runs at full speed, then slower and slower to the lowest stable speed – about
   2 minutes. The values are kept in the controller (EEPROM).

Without a calibration the controller refuses to drive (`ERR: CALIBRATION REQUIRED`); the
autopilot page shows the state. A failed calibration keeps the values saved before.

## Serial commands (both controllers)

115200 baud, one command per line.

| Command | Meaning |
|---|---|
| `L[v]R[v]` | both wheels, -100..100 (`L[20]R[-20]` = straight forward on the RTK Easy rover) |
| `L[v]` / `R[v]` | one wheel |
| `[0]` | stop both wheels |
| `[CAL]` | calibration (wheels lifted) |
| `[CALDATA]` | saved calibration values, or `CALIBRATION REQUIRED` |
| `[BAT]` | `BAT=24.60` battery voltage |
| `BAT[24.6]` | calibrate the battery reading to the voltage you measured |
| `[STAT]` | commands, targets, speeds, PWM and battery voltage |
| `[LOG]` | `[STAT]` once a second on / off |
| `[PLOT]` | values for the Arduino Serial Plotter on / off (target, ramp, speed, PWM) |

- **Watchdog:** when no `L[..]` / `R[..]` / `[0]` arrives for 0.5 s while a wheel turns, both
  wheels stop and `WDT` is printed. The autopilot repeats its command every 100 ms, the
  joystick every 150 ms.
- **Wheel signs:** the right motor is mirrored, so straight forward is `L[+v]R[-v]`.

## Connecting to the autopilot

| Autopilot (ESP32) | Wheel controller |
|---|---|
| UART0 TX | RX |
| UART0 RX | TX |
| GND | GND |

## Media in this folder

| File | |
|---|---|
| `media/bldc_controller.mp4`, `media/brushed_controller.mp4` | short videos (14 s each) |
| `media/*_board_*.jpg`, `media/*_install.jpg` | photos of the boards and the installation |
| `media/bldc_wiring.jpg` | BLDC connection overview |

## Contact

Interested in the controllers or the RTK Easy rover? Write to
[keiskis.km@gmail.com](mailto:keiskis.km@gmail.com) – boards are made to order.
