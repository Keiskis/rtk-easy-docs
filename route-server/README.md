[← RTK Easy](../README.md)

# Route server

A small box on your local network that keeps your mowing plots and their routes. You draw a field
on the map, choose the mowing pattern, and the route is planned and saved. The
[autopilot](../autopilot/) fetches it from the server and reports back while it drives, so you can
see where the rover is and what is already mowed, from any phone or computer on the network.

<p align="center">
  <img src="media/page_desktop.png" width="100%" alt="Route server page in a browser (LT): plots, the planned route and the mowed area">
</p>

<p align="center">
  <img src="media/srv_board_oled.jpg" width="40%" alt="Route server board with OLED and Wi-Fi antenna">
  <img src="media/srv_case.jpg" width="27%" alt="Route server in its case, powered over USB">
</p>

## What it does

The page works in four steps, the same as the public
[RTK Easy route planner](https://rtk-easy.eu):

1. **Plots** – up to 4 plots with name, area, number of waypoints and size. A tag shows which rover
   is mowing which plot.
2. **Field** – draw the field edge on the map or import it (GeoJSON, KML, Mission Planner
   `.poly`, ArduPilot fence / mission, CSV). Add obstacles and **no-mow zones** (a path or a
   driveway the rover may cross with the blade off). Mark edges as hard or soft. Fields recorded by
   the rover itself arrive here too.
3. **Mowing pattern** – edge laps + stripes, or spiral; cut width, overlap, rover size. Robots that
   cannot turn on the spot get a turning radius, and the server can use reverse driving for turns.
   The route is planned again after every change.
4. **Rover** – progress (waypoint i of N), RTK state, the rover's live position and heading, and
   the mowed track on the map.

<p align="center">
  <img src="media/page_route_saved.png" width="32%" alt="Phone: the field sent by the rover, route planned and saved (24 waypoints)">
  <img src="media/page_mowing.png" width="32%" alt="Phone: the rover is mowing the plot, the mowed area shown on the map">
</p>

The whole test – rover, autopilot app and this page side by side – is in the
[autopilot video](../autopilot/).

- **Several rovers** – one rover per plot can mow at the same time. Each plot keeps its own resume
  point and mowed track.
- **Safe while mowing** – the plot being mowed cannot be changed until the rover stops.
- **Base check** – a warning when the RTK base has moved since the plot was saved.
- **Export** – plot file, ArduPilot fence, or the route as a Mission Planner mission.
- **Works offline** – the map library and fonts are inside the device, so the page also works on
  the server's own Wi-Fi; only the map background needs internet.
- **Phone or computer** – the page fits both, in EN / LT / RU.

## Settings

The gear button opens the settings: **Wi-Fi**, **Planner** (route planner address), **Licence**,
**PIN** and **Backup**.

<p align="center">
  <img src="media/dlg_planner.png" width="45%" alt="Settings: route planner address">
  <img src="media/dlg_licence.png" width="45%" alt="Settings: licence activation">
</p>

- **Planner** – the route is calculated by the RTK Easy planner service: online (default, needs
  internet) or on your own computer.
- **PIN** – optional, 4–8 digits. Changing plots or settings asks for it; viewing never does.
- **Backup** – all plots and routes in one file, and restore.

## Getting started

1. Power the route server (USB, 5 V).
2. The first time, connect to its own Wi-Fi **RTK-EASY-SERVER** (password `12345678`) and open
   **http://192.168.4.1**.
3. Gear button → *Wi-Fi*: choose your network. After the restart, the server's address on your
   network is shown on the OLED.
4. Open that address, choose a plot, and draw or import the field. Pick the pattern and press *Save*.
5. On the autopilot: *Settings → Route server*, enter the same address and choose the plot.

## Licence

| | Plots |
|---|---|
| Free | 1 |
| With licence | 4 |

*Settings → Licence* shows the device ID and a request code. Send it to RTK Easy and paste the
activation key you get back. Without the licence, the extra plots keep their data and can be viewed,
but they cannot be saved or driven.

## Contact

Questions or interested in a route server? Write to
[keiskis.km@gmail.com](mailto:keiskis.km@gmail.com).
