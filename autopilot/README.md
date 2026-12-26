[← RTK Easy](../README.md)

# Autopilot

A rover that drives a mowing route by itself, with centimetre-level accuracy. It has two GNSS
antennas, so it knows its position and its true heading from RTK alone. It needs no compass and
does not have to drive first to find its direction. The app runs in the phone's browser: you drive,
record a field, choose a plot and start the autopilot.

**Real test on a public sports ground:** the rover mows plot P1 (24 waypoints), with the autopilot
app and the route server page next to it. Speeded up 4×; click the picture for the video.

<p align="center">
  <a href="media/autopilot_demo.mp4"><img src="media/autopilot_demo_poster.jpg" width="100%" alt="Autopilot test: the rover, the autopilot app and the route server page (video, 4× speed)"></a>
</p>

<p align="center">
  <img src="media/app_real_driving.png" width="32%" alt="Autopilot tab: driving, waypoint 9 of 24, turning on the spot">
  <img src="media/app_real_wp23.png" width="32%" alt="Autopilot tab: waypoint 23 of 24">
  <img src="media/app_plot.png" width="32%" alt="Plot tab: plots from the route server">
</p>

<p align="center">
  <img src="media/rover_side.jpg" width="56%" alt="Test rover: hoverboard BLDC wheels, two GNSS antennas, autopilot board and BLDC wheel controller">
  <img src="media/rover_top.jpg" width="38%" alt="Test rover from above: front and rear GNSS antenna on the centre line">
</p>

## Two versions

| | PX1172 | 2 × PX1105 |
|---|---|---|
| GNSS | SkyTraq PX1172RH: one heading receiver with two antenna inputs | two SkyTraq PX1105R modules (moving base + rover) |
| Heading | from the receiver | from the rear module to the front one |
| Board | ESP32 + receiver on one board, OLED on the back | ESP32 + two modules on one board, OLED on the back |

Both versions run the same app and work in the same way. The ESP32 sets up the GNSS modules itself
at every start, so there is nothing to configure in the receivers.

<p align="center">
  <img src="media/ap_boards_top.jpg" width="45%" alt="Autopilot boards: 2 × PX1105 (top) and PX1172RH (bottom)">
  <img src="media/ap_boards_back.jpg" width="45%" alt="Back of the boards with the OLED displays">
</p>
<p align="center">
  <img src="media/ap_px1172_front.jpg" width="24%" alt="PX1172 autopilot with two GNSS antenna pigtails and Wi-Fi antenna">
  <img src="media/ap_px1172_back.jpg" width="24%" alt="PX1172 autopilot, OLED side">
  <img src="media/ap_px1105_front.jpg" width="24%" alt="2 × PX1105 autopilot with antenna pigtails">
  <img src="media/ap_px1105_back.jpg" width="24%" alt="2 × PX1105 autopilot, OLED side">
</p>

**2 × PX1105 version on a four-wheel rover:** the same kind of test, with the route server page
next to the rover. Speeded up 3×; click the picture for the video.

<p align="center">
  <a href="media/autopilot_px1105_demo.mp4"><img src="media/autopilot_px1105_demo_poster.jpg" width="100%" alt="2 × PX1105 autopilot on a four-wheel rover with the route server page (video, 3× speed)"></a>
</p>

## What it does

- **Drives the route** from the [route server](../route-server/). It follows the lines smoothly,
  slows down at sharp corners and turns on the spot. It can also drive backwards where the route
  says so.
- **Any route length.** The rover reads the route from the server piece by piece while it drives.
  It reports its progress every second, so the route server shows where it is and what is mowed.
- **Continues where it stopped.** *Start autopilot* resumes the route; *From the beginning*
  starts again from the first point.
- **Blade.** The blade motor (on a relay or driver) is switched on only on the mowing parts of the
  route. It stays off on the way to the start, on transfers, over no-mow zones and at every stop.
- **Bumpers.** If a front bumper is hit, the wheels and the blade stop at once. The rover backs off,
  drives round the obstacle and goes back onto the route. Later passes avoid the same spot.
- **Safe stops.** If RTK FIX or the heading is lost, the rover waits. It continues by itself when RTK
  is back, and stops the autopilot after a minute. The big STOP button on the map always works.
- **Battery guard.** It shows the voltage and charge. When the battery is low, the autopilot stops;
  after charging it continues from the same point.
- **Rotation centre.** The position used for driving and recording is the rover's centre of
  rotation, where the blade is, not the antenna. Enter the distance in *Settings → Wheels*, or press
  *Measure*: the rover turns once on the spot and finds it by itself.
- **Wheel controllers.** It works with both [RTK Easy wheel controllers](../wheel-controllers/)
  (BLDC and brushed), shows their state and starts their calibration from the app.

## Record a field by driving

You can mark out a field without a map. Drive round it with the joystick and the rover records the
edge itself: straight edges give few points, curves as many as needed. Press again at the start
point and the area is closed. Record obstacles and no-mow zones the same way, then
*Send to P1…P4*. The route server plans the mowing route, and the rover takes it as soon as it is
saved.

<p align="center">
  <img src="media/app_real_record.png" width="32%" alt="Record tab: recording the field edge while driving, 2 points">
  <img src="media/app_real_sent.png" width="32%" alt="Field edge with 4 points sent to P1">
  <img src="media/app_real_ready.png" width="32%" alt="Route received from the server: ready to start the autopilot">
</p>

## Settings

Settings open as a sheet in the app (EN / LT / RU). Speeds, distances and the display take effect at
once; only Wi-Fi, corrections and GPIO changes restart the rover.

<p align="center">
  <img src="media/app_set_rtk.png" width="24%" alt="Settings: RTK corrections from an NTRIP caster or an RTK Easy base">
  <img src="media/app_set_server.png" width="24%" alt="Settings: route server address and rover name">
  <img src="media/app_set_rover.png" width="24%" alt="Settings: speeds, arrival distance, blade and bumpers">
  <img src="media/app_set_wheels.png" width="24%" alt="Settings: wheel calibration, rotation centre, battery">
</p>

- **Wi-Fi** – your network (or the rover's own Wi-Fi in the field).
- **RTK** – corrections from an NTRIP caster or directly from an [RTK Easy base](../base-rover/).
- **Route server** – its address and the rover's name, as shown on the server.
- **Rover** – straight and turn speed, arrival distance, heading tolerance, blade and bumpers.
- **Wheels** – manual control style, wheel controller calibration, rotation centre, battery limits.
- **Device** – licence, display, firmware version.

## Getting started

1. Mount the two GNSS antennas on the rover, one at the front and one at the back, along its
   centre line. Connect the wheel controller to the autopilot's serial port.
2. Power on. With no known Wi-Fi, the rover makes its own network **RTK-EASY-ROVER**
   (password `12345678`). Connect and open **http://192.168.4.1**.
3. Gear button → *Wi-Fi*: choose your network. After the restart the rover's address is on the OLED,
   or open **http://rtk-rover.local**.
4. *Settings → RTK*: enter your NTRIP caster, or the address of your RTK Easy base.
5. *Settings → Wheels*: lift the rover so the wheels turn freely and press *Calibrate* (once).
   Then set the rotation centre.
6. *Settings → Route server*: enter the server address. On the *Plot* tab, choose a plot and start
   the autopilot.

Tip: add the page to the phone's home screen (browser menu → *Add to Home screen*) and it opens like
an app.

## Licence and DEMO

Without a licence the autopilot runs as **DEMO**: the whole app works with a virtual rover on the
map, and the joystick and wheel calibration move the real wheels. The autopilot itself drives only
the virtual rover, and the blade stays off. That lets you try everything before buying.

The licence is activated in *Settings → Device*. The device shows a request code; send it to
RTK Easy and paste the key you get back. One licence also covers the dual-antenna rover firmware.

## Contact

Questions or interested in an autopilot? Write to
[keiskis.km@gmail.com](mailto:keiskis.km@gmail.com).
