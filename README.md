# Airport Code Quiz

A small browser game for phones. You see a three-letter airport code and guess the city and airport name, then tick which Lufthansa Group airlines fly there.

**Note: the airline data has not been verified yet and may contain errors.**

## Play

Open `index.html` in a browser, or host it with GitHub Pages (see below). No build step, no server, no dependencies.

## Rules

| Step | Points |
|---|---|
| City correct | 1 |
| Airport name correct (in addition) | 2 |
| All airlines correct (exact set) | 3 |
| Each wrongly ticked airline (if not all correct) | -1 |
| Correct tick when set is wrong | 0 |

- A game has 5 rounds. Airports are drawn at random.
- Airline points per airport never drop below 0.
- English and German spellings are accepted (for example Mailand / Milan).
- Seasonal flights count.
- The best score is stored in the browser (`localStorage`).

Airlines to tick: Lufthansa, Eurowings, Discover Airlines, Lufthansa City Airlines.

## Data

All airports are in the `AIRPORTS` list in `index.html`:

```js
["JFK", "New York|New York City", "John F. Kennedy|JFK|Kennedy", "LH LX OS SN AZ", 1]
//  code   cities (first shown | alternatives)    airport names (first shown | alternatives)   airline codes    checked
```

Airline codes: `LH` Lufthansa, `EW` Eurowings, `4Y` Discover, `VL` Lufthansa City Airlines. Other codes in the data (`LX`, `OS`, `SN`, `AZ`, `WK`) are kept for later extension.

To change points or the number of rounds, edit `POINTS` and `ROUNDS` at the top of the script.

### Data status (December 2026)

| Airline | Source | Status |
|---|---|---|
| Lufthansa City Airlines | Official route map (screenshot, 5 Dec 2026) | Checked against source |
| Discover Airlines | [FlightConnections](https://www.flightconnections.com/route-map-discover-airlines-4y) | Checked against third-party source |
| Eurowings | [FlightConnections](https://www.flightconnections.com/de/eurowings-ew-fl%C3%BCge) (about 2 Nov 2026) | Checked against third-party source |
| Lufthansa | [FlightConnections](https://www.flightconnections.com/route-map-lufthansa-lh) (about 2 Nov 2026) | Checked against third-party source |

Third-party data does not mark seasonal routes, and no source is official except the Lufthansa City map. The whole dataset still needs a manual review. Treat it as unverified.

## Host on GitHub Pages

1. Create a public repository and upload `index.html` and this README.
2. Go to Settings, Pages, choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The game appears at `https://<username>.github.io/<repository>/`.

## Ideas for later

- Move the data to `airports.json` with source and check date per airline.
- Mode where the player sees the city and guesses the code.
- Regions or difficulty levels.
- Script that refreshes airline data from an API.

## Disclaimer

Unofficial private project. It is not affiliated with Lufthansa Group or its airlines. Airline names are used for identification only.
