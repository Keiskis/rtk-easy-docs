# RTK Easy

Centimetre-accurate RTK GNSS for robots, mowers and field work – from a simple base / rover
pair to a dual-antenna rover that drives a planned route by itself. All devices are built around
an ESP32 and set up from a web page in the browser.

Website: [rtk-easy.eu](https://rtk-easy.eu)

## Products

| Product | What it is | Docs |
|---|---|---|
| **Base / Rover** | RTK base station and rover (SkyTraq PX1122 / PX1105). The base sends corrections over NTRIP or directly; the rover gets RTK FIX. | coming soon |
| **Dual-antenna rover** | Rover with two antennas: RTK position and true heading without a compass (PX1172 / 2 × PX1105). | coming soon |
| **Autopilot** | Dual-antenna rover that drives a route by itself: line following, turning on the spot, blade, bumpers, battery guard. Phone app: drive, record a field, choose a plot. | coming soon |
| **Route server** | ESP32 + OLED on the local network: keeps the plots and their mowing routes, the rovers fetch their route from it. | coming soon |
| **Wi-Fi robot controller** | Drive a robot from a phone over Wi-Fi; it reacts to obstacles. | coming soon |
| **Wheel controllers** | BLDC (Hall) and brushed DC (back-EMF) wheel controllers with speed regulation, for skid-steer rovers. | [wheel-controllers](wheel-controllers/) |

## How it fits together

```
 Base ──corrections (NTRIP / direct)──▶ Rover / Autopilot ──L[..]R[..]──▶ Wheel controller ──▶ motors
                                              ▲
                     Route server ──routes────┘        Phone ──Wi-Fi──▶ Autopilot app
```

## Contact

Interested in RTK Easy? Write to [keiskis.km@gmail.com](mailto:keiskis.km@gmail.com) – devices are
made to order.
