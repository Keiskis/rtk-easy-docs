[← RTK Easy](../README.md)

# Wi-Fi robot controller (Robot-control)

Drive your robot from a phone – or let it mow by itself. An ESP32 makes its own Wi-Fi network;
join it with the phone and the control page opens by itself. No app, no internet, no router
needed.

<p>
  <img src="media/drive_manual.png" width="32%" alt="Drive tab: joystick">
  <img src="media/drive_auto.png" width="32%" alt="Drive tab: AUTO mode running">
  <img src="media/drive_bumper.png" width="32%" alt="Drive tab: bumper hit, backing off">
</p>

*Drive tab – joystick, AUTO running, and AUTO backing off after a hit on the left bumper.*

## What it does

- **Manual driving** with an on-screen joystick: forward / back, turning on the spot and
  everything in between. Max speed and turn speed are set with sliders.
- **AUTO mode – bump-and-turn mowing.** The robot drives straight; on a bumper hit it stops,
  pauses the blade, backs off, turns away from the obstacle by a random angle and goes on.
- **Blade on / off** from the page (asks before switching on), or switched by AUTO.
- **Battery voltage and wheel speeds** shown live; the bumper state lights up (L / R).
- **Wheel controller tools**: calibration, battery reading correction, status and any command
  – right from the phone.
- English and Lithuanian page (LT / EN button).

## Safety

- The wheels move only while the joystick is held: release = stop. A closed page, a locked
  screen or lost Wi-Fi stop the robot within 0.3 s.
- A pressed bumper allows only driving back (or turning on the spot) in manual mode.
- AUTO stops by itself when the robot is stuck (8 hits in 30 s), the run time is over, the
  battery is low, or on STOP, the start / stop button or the joystick.
- The blade is off at power-on, goes off on STOP and when no phone is connected in manual mode,
  and a safety task switches it off if the program hangs.
- The wheel controller's own watchdog stops the wheels 0.5 s after the commands stop.

## Settings and wheel controller

<p>
  <img src="media/settings.png" width="32%" alt="Settings tab">
  <img src="media/controller.png" width="32%" alt="Controller tab">
  <img src="media/drive_not_calibrated.png" width="32%" alt="Drive tab: wheel controller not calibrated">
</p>

*Settings, Controller tab, and the warning shown while the wheel controller is not calibrated.*

- **Manual driving:** acceleration ramp, invert direction, swap left and right wheel.
- **AUTO:** speed, backing time after a hit, run time limit, battery limit, blade on in AUTO.
- **Wiring (GPIO):** which pins the blade, the bumpers and the start / stop button use, and the
  bumper switch type (normally open / normally closed).
- **Wi-Fi:** password of the robot's network.
- **Controller tab:** calibration state and the *Calibrate* button, battery, status, calibration
  data, stop, correct the battery reading, send any command; the replies appear in the window.

## Hardware

An ESP32 DevKit and one of the [RTK Easy wheel controllers](../wheel-controllers/)
(BLDC or brushed). An OLED display is optional.

<p align="center">
  <img src="media/wifi_board_top.jpg" width="32%" alt="Wi-Fi controller board: ESP32-WROOM, UART and GPIO headers">
  <img src="media/wifi_board_antenna.jpg" width="32%" alt="Wi-Fi controller with external Wi-Fi antenna">
  <img src="media/wifi_board_back.jpg" width="32%" alt="Back of the board with the OLED place">
</p>

| ESP32 | To |
|---|---|
| GPIO 17 (TX) / GPIO 16 (RX) | wheel controller RX / TX, common GND |
| GPIO 25 | blade motor driver / relay (HIGH = on; give the driver input a pull-down) |
| GPIO 26 / 27 | left / right bumper switch to GND |
| GPIO 33 | start / stop button to GND (optional) |
| GPIO 2 | status LED (the blue LED on the DevKit) |

The GPIOs can be changed in *Settings → Wiring* (free pins: 33, 25, 26, 27, 14).

**Status LED:** short flash every 2 s = waiting for a phone · on = phone connected ·
slow blink = AUTO running · double flash = problem (not calibrated, AUTO stopped) ·
fast blink = calibration running.

## Getting started

1. Power the robot. Join the Wi-Fi network **Robot-control** (password **12345678** – change it
   in *Settings → Wi-Fi*).
2. The page opens by itself; if not, open **http://192.168.4.1**.
3. First time only: lift the robot so the wheels turn freely and press **Calibrate** (about
   2 minutes).
4. Drive with the joystick, or press **AUTO: START**.
