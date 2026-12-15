# Meep Meep — NM Rail Runner

An unofficial mobile app prototype for the [New Mexico Rail Runner Express](https://www.riometro.org/). Not affiliated with Rio Metro. It includes a next-train countdown, editable route selection, the full list of daily departures, and "My Train": pick your train and a tiny pixel train shows where it's scheduled to be along your route.

**▶ [https://sprouticus.github.io/meep-meep/](https://sprouticus.github.io/meep-meep/)** — best viewed on a phone, or in a desktop browser (it renders inside a phone frame).

<p align="center">
  <img src="screenshots/today.png" width="260" alt="Today screen: the next northbound train from Montaño to Santa Fe Depot leaves in 17 minutes, with the day's departures listed below">
  <img src="screenshots/plan-your-trip.png" width="260" alt="Plan your trip sheet: choose northbound or southbound, then the departing and arriving stations">
  <img src="screenshots/my-train.png" width="260" alt="My Train: the selected 7:29 AM train stays pinned at the top of the list, with a pixel train showing its scheduled position along the route">
</p>
<p align="center"><sub><b>Today</b> · <b>Plan your trip</b> · <b>My Train</b></sub></p>

Design prototype, and the design reference for the native app. Schedule data comes from Rio Metro's official GTFS feed (weekday, Saturday, Sunday, and holiday service). These are published times, not live positions or delays. For the official schedule, check [riometro.org](https://www.riometro.org/).

Single-file HTML/CSS/JS, no build step: just open `index.html`. To preview a time of day, add `?time=16:30` to the address.

MIT
