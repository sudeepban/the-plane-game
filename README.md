# The Plane Game

A game clock and departures board for a tabletop airport game, made for playing on a tablet. Everything is in one self-contained HTML file, `index.html`.

## Playing

Play it at **https://kiranpie.com/the-plane-game/**, or open `index.html` in a browser. It needs no install and no server.

- **Profiles:** switch between **Katonah** and **Beach House** at the top. Each profile has its own airports, standard flight times, departures board and flight log.

- **Game clock:** a split-flap clock that runs faster than real time. By default, one game hour takes 60 real seconds. Change the speed, pause, or set the day and time in **Settings**.
- **Schedule flight:** pick a 3-digit flight number, a takeoff and a landing airport, the day, and the flight time, then add the flight to the board. You can tag each flight with person colors, one color per player on board.
- **Departures board:** flights move from Scheduled to Boarding to Flying to Landed. Each flight shows **On time** or **Late**, and flights taking off within the next game hour glow.
- **Flight log:** landed and cancelled flights, including whether each landed on time.
- **Standard flight times:** set how long each route takes in **Settings → Standard flight times**. The schedule form then fills in the landing time.
- **Sound:** split-flap clatter when the board changes, a quiet tick each game minute, a chime every hour, a longer chime at midnight, boarding and takeoff sounds, and calls when a flight's takeoff or landing time arrives. All sounds are generated in the browser, so there are no audio files. Tap the page once to let the browser play sound.
- **Sign flicker:** signs flicker now and then like an old airport display. Turn it off in **Settings → Look**.

## What is saved

The airports and standard flight times built into `index.html` (see below) are the same on every device. Changes made on screen stay in the browser on that device: speed, sound, flicker, the last profile used, and any route times changed in **Settings**. Flights, the flight log and the clock's position are only kept while the page is open. Reloading the page starts the game over.

## Customizing

Profiles are listed near the top of the script in `index.html`:

```js
var PROFILES = [
  { id: "katonah", name: "Katonah",
    airports: [ {code:"BLK", city:"Greenblank Hub", name:""}, ... ],
    times: { "BLK-PLC": 3 } },
  { id: "beach", name: "Beach House", airports: [ ... ], times: {} }
];
```

- **airports:** a 3-letter code and a name for each airport.
- **times:** standard flight times in whole hours, used in both directions. Each key is the two codes in alphabetical order, joined by a dash.
- To add a profile, add another entry with its own `id`.

The Beach House airports are placeholders for now.

To build on-screen route times into the file, open **Settings → Standard flight times → Edit flight times**, press **Copy times**, and paste the text into that profile's `times`.

Person colors are in the `COLORS` list below `PROFILES`.

## Hosting

GitHub Pages serves the `main` branch at https://kiranpie.com/the-plane-game/. Each push to `main` updates the site within a minute or two.
