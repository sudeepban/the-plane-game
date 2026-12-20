# The Plane Game

A game clock and departures board for a tabletop airport game, made for playing on a tablet. Everything is in one self-contained HTML file, `index.html`.

## Playing

Open `index.html` in a browser. It needs no install and no server.

- **Game clock:** a split-flap clock that runs faster than real time. By default, one game hour takes 60 real seconds. Change the speed, pause, or set the day and time in **Settings**.
- **Schedule flight:** pick a 3-digit flight number, a takeoff and a landing airport, the day, and the flight time, then add the flight to the board. You can tag each flight with person colors, one color per player on board.
- **Departures board:** flights move from Scheduled to Boarding to Flying to Landed. Each flight shows **On time** or **Late**, and flights taking off within the next game hour glow.
- **Flight log:** landed and cancelled flights, including whether each landed on time.
- **Standard flight times:** set how long each route takes in **Settings → Standard flight times**. The schedule form then fills in the landing time.
- **Sound:** split-flap clatter when the board changes, a quiet tick each game minute, a chime every hour, a longer chime at midnight, boarding and takeoff sounds, and calls when a flight's takeoff or landing time arrives. All sounds are generated in the browser, so there are no audio files. Tap the page once to let the browser play sound.
- **Sign flicker:** signs flicker now and then like an old airport display. Turn it off in **Settings → Look**.

## What is saved

Settings stay in the browser on each device: speed, sound, flicker and standard flight times. Flights, the flight log and the clock's position are only kept while the page is open. Reloading the page starts the game over.

## Customizing

The airports are listed near the top of the script in `index.html`:

```js
var AIRPORTS = [
  {code:"BLK", city:"Greenblank Hub", name:""},
  ...
];
```

Change the codes and names to match your board. Person colors are in the `COLORS` list right below.

### Making another edition (e.g. a beach house edition)

The simplest way is to copy `index.html` into a folder for the edition, such as `editions/beach-house/index.html`, and change its `AIRPORTS` list and title.

Standard flight times are saved by airport code, so an edition with different codes keeps its own set of times. Two editions that use the same codes would share times on the same device.

## Hosting with GitHub Pages (optional)

To play from a link on any device, turn on GitHub Pages for this repo in **Settings → Pages**: deploy from the `main` branch, root folder. The game will then be at `https://sudeepban.github.io/the-plane-game/`. Pages may not be available for a private repo on a free plan.
