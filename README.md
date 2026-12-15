# Single-driver client demo

Open `index.html` in Safari or another browser. On an iPhone or iPad, serve this folder from a computer on the same Wi-Fi network with `python3 -m http.server 8000 --bind 0.0.0.0`, then open the computer's LAN address at port 8000 in Safari.

## Walkthrough

Select a Ward, claim it, start patrol, and tap **Replay next recorded pass**. Each step adds a batch of newly covered street pieces from the recorded November 10 drive, even when those streets are outside the claimed Ward. Release a Ward at any stage. Stop pauses the replay; start resumes it. Reset restores the initial coverage.

## Data and method

- Baseline: cleaned patrol GPS exports from November 3–9, 2026 inclusive. November 7 and 8 contain no observations; missing coverage evidence is counted as due.
- Replay: November 10 observations, grouped by vehicle and ordered by capture time. The demo embeds nine batches of newly matched road pieces, without raw GPS rows, timestamps, addresses or vehicle identifiers.
- Geometry: [completed 22-zone map package](https://drive.google.com/file/d/1Y7zFMszi87cP_TLclSBl_JxB1QumFHef/view), including the road centerlines in the interactive map, plus the official Town boundary. This replaces the previous 16-zone draft.
- Roads are clipped to Town limits, assigned once to a draft zone in numerical order for overlaps, and split into pieces of at most 20 meters. A piece receives estimated coverage when its midpoint lies within 18 meters of a moving GPS observation pair with aligned direction (within 35 degrees), elapsed time at most 60 seconds and positive odometer change. Only assigned road pieces form the denominator.
- Initial estimate: 13.74 of 28.79 mapped miles covered (47.7%). Replay adds 1.74 miles, finishing at approximately 53.8%. These are approximate evidence-based coverage metrics for the fixed demonstration period. They require field validation before operational use.

## Rebuild the fixture

Install Python dependencies `shapely`, `pyproj`, `numpy`, and `scipy`. Save the completed map ZIP and the eight daily cleaned CSVs locally, and save the Town boundary GeoJSON as `boundary` in the CSV directory.

```sh
python demo/build_history.py /path/to/numbered-map.zip /path/to/cleaned-folder > fixture.json
```

Replace the JSON value of `const fixture` in the HTML with this output. Keep source patrol files outside the repository. The demo runs in memory and has no database, network API, sign-in, or live GPS.
