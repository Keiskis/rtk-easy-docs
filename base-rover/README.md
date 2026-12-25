[← RTK Easy](../README.md)

# RTK Easy Base / Rover

A base station and a rover for centimetre RTK. The base sends its corrections to an NTRIP
caster over Wi-Fi; the rover takes them from the caster over Wi-Fi and gives out the RTK
position (NMEA) on its UART. No radio link, no cables between the two – both only need Wi-Fi
with internet.

The same board is made in two versions:

| | **L1/L2 board** | **L1/L5 board** |
|---|---|---|
| GNSS module | SkyTraq PX1122R | SkyTraq PX1105R |
| Bands | L1 + L2 | L1 + L5 |
| Works as | Base or Rover (firmware) | Base or Rover (firmware) |

<p>
  <img src="media/px1122_l1l2_kit.jpg" width="24%" alt="L1/L2 board with Wi-Fi and GNSS antennas">
  <img src="media/px1105_l1l5_kit.jpg" width="24%" alt="L1/L5 board with Wi-Fi and GNSS antennas">
  <img src="media/boards_top.jpg" width="24%" alt="L1/L2 and L1/L5 boards, top">
  <img src="media/boards_bottom.jpg" width="24%" alt="L1/L2 and L1/L5 boards, bottom">
</p>

*L1/L2 and L1/L5 boards with their Wi-Fi and GNSS antennas; both boards from the top and from
the bottom.*

## What you get

<a href="https://rtk-easy.eu/viewer/"><img src="media/gnss_viewer.png" alt="Rover in the RTK Easy GNSS viewer: RTK FIX, position scatter"></a>

*The rover in the [RTK Easy GNSS viewer](https://rtk-easy.eu/viewer/): RTK FIX at 8 Hz, 26 satellites used; 180 s at one place
stay within CEP 0.9 cm (σ east 0.6 cm, σ north 1.5 cm). Map and coordinates blurred.*

## How it works

```
 Base ──RTCM over Wi-Fi──▶ NTRIP caster ──RTCM over Wi-Fi──▶ Rover ──NMEA (UART)──▶ your device
```

- **Base:** finds its own position (survey) or uses known coordinates, and sends RTCM
  corrections to the caster. While the survey runs, the page shows how far it is; the
  corrections start when it is done.
- **Rover:** connects to the caster, sends its position to it (GGA, for network / VRS casters),
  feeds the corrections to the GNSS module and gives out complete NMEA sentences on the UART
  (115200 baud) – ready for a robot, an autopilot, a PC or a tablet app.
- Any NTRIP caster works: your own, a free one (e.g. Emlid Caster, RTK2go) or a network service
  for the rover.

## Setup – all in the browser

The board has a configuration mode with its own Wi-Fi network:

1. Close the configuration switch / jumper (IO22 to GND), or send `$PRTKE,CONFIG,ON` over the
   UART. A new board without a licence starts in configuration mode by itself.
2. Join the Wi-Fi **RTK-EASY-BASE-xxxx** or **RTK-EASY-ROVER-xxxx** (password `rtk-easy`); the
   page opens by itself, or open **http://192.168.4.1**.
3. **Licence** – enter the activation code (checked online), or a licence key for the
   request code shown on the page.
4. **Wi-Fi** – *Find networks*, choose yours, enter the password.
5. **NTRIP** – caster, port, mount point and password (the rover also a user name).
6. **Base position** (base only) – *Survey* (time and accuracy) or *Known coordinates*. The
   survey result can be taken over as known coordinates with one click, so the next start works
   at once.
7. Open the switch (or *Finish configuration*) – the board goes to normal work. The base keeps
   sending and the rover keeps giving out NMEA while the page is open.

<p>
  <img src="media/base_status.png" width="24%" alt="Base: status and base position">
  <img src="media/base_survey.png" width="24%" alt="Base: survey in progress">
  <img src="media/base_ntrip.png" width="24%" alt="Base: NTRIP settings">
  <img src="media/rover_status.png" width="24%" alt="Rover: status with RTK FIX">
</p>
<p>
  <img src="media/rover_wifi.png" width="24%" alt="Rover: Wi-Fi with the network list">
  <img src="media/rover_licence.png" width="24%" alt="Rover: licence activation">
</p>

*Base: status, survey in progress, NTRIP. Rover: status with RTK FIX, Wi-Fi, licence
activation.*

The page is in English, Lithuanian and Russian. *Status* shows Wi-Fi, NTRIP (with the caster's
answer), corrections, GNSS and – on the base – the survey; *GNSS diagnostics* shows what the
GNSS module reports. *Device* has restart and *Erase settings* (the licence stays).

## Status LED

In normal work the LED repeats groups of flashes, with a pause between the groups:

| Group | Short flashes | Long flashes |
|---|---|---|
| 1 flash – Wi-Fi | connected | not connected |
| 2 flashes – NTRIP | connected | not connected |
| 3 / 4 flashes – GNSS (rover only) | 3 = GPS / FLOAT, 4 = **RTK FIX** | 3 long = no position |

Fast short flashes = configuration mode. Double flash with a pause = licence not activated.
The board also has **LINK** and **PPS** LEDs of the GNSS module; the status LED is repeated on
GPIO 21 for a LED on the case.

## Connections

| | |
|---|---|
| UART header | GND, 3.3V, RX, TX – **3.3 V logic, 5 V damages the board** |
| RF | GNSS antenna (u.FL) |
| ESP32 antenna | Wi-Fi antenna (u.FL) |
| IO22 | configuration switch / jumper to GND |

## Contact

Interested in RTK Easy? Write to [keiskis.km@gmail.com](mailto:keiskis.km@gmail.com).
