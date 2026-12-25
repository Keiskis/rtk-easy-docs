# RTK Easy

**RTK without the hard part.** Centimetre-accurate positioning for your robot, mower or field
work – buy it, set it up, use it.

RTK is usually a project of its own: choosing GNSS modules, configuring them byte by byte,
soldering, setting up a base, an NTRIP caster, corrections, antennas… RTK Easy is made for
people who simply want RTK to work, without becoming RTK or electronics experts first.

- **Ready to use.** The devices come assembled and programmed – no soldering, no module
  configuration, no firmware to build.
- **Set up in the browser.** Each device opens its own web page: enter your Wi-Fi and the
  correction source, and it runs. No apps to install, no command line.
- **It just works together.** Base, rover, autopilot, route server and wheel controllers are made
  to fit each other – plug them in and they talk.
- **Easy means easy.** Not a kit of parts and a long manual: you put it on your robot and use it.

Like to build things yourself? Some devices can also be made DIY: the firmware is flashed
from the website in the browser, and the licence is bought later.

Website: [rtk-easy.eu](https://rtk-easy.eu)

## Products

| Product | What it is | Docs |
|---|---|---|
| **Base / Rover** | RTK base station and rover (SkyTraq PX1122R L1/L2 or PX1105R L1/L5). The base sends corrections to an NTRIP caster over Wi-Fi; the rover takes them over Wi-Fi and gives out the RTK position. | [base-rover](base-rover/) |
| **Dual-antenna rover** | Rover with two antennas: RTK position and true heading without a compass (PX1172 / 2 × PX1105). | coming soon |
| **Autopilot** | Dual-antenna rover that drives a route by itself: line following, turning on the spot, blade, bumpers, battery guard. Phone app: drive, record a field, choose a plot. | [autopilot](autopilot/) |
| **Route server** | ESP32 + OLED on the local network: keeps the plots and their mowing routes, the rovers fetch their route from it and report their progress. | [route-server](route-server/) |
| **Wi-Fi robot controller** | Drive a robot from a phone over Wi-Fi, or let it mow by itself: bumpers, blade, battery. | [wifi-controller](wifi-controller/) |
| **Wheel controllers** | BLDC (Hall) and brushed DC (back-EMF) wheel controllers with speed regulation, for skid-steer rovers. | [wheel-controllers](wheel-controllers/) |

## How it fits together

```
 Base ──corrections via NTRIP caster──▶ Rover / Autopilot ──L[..]R[..]──▶ Wheel controller ──▶ motors
                                              ▲
                     Route server ──routes────┘        Phone ──Wi-Fi──▶ Autopilot app
```

## Contact

Interested in RTK Easy? Write to [keiskis.km@gmail.com](mailto:keiskis.km@gmail.com) – devices are
made to order.
