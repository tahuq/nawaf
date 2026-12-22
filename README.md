# jihum

Bounding box calculator CLI: jihum works out enclosing rectangles for latitude and longitude data, needing zero setup and no extra libraries.

Python code by the name jihum that derives map extents from your points.


## Where to read more

- every invocation and option is described in USAGE.md
- DESIGN.md explains the chosen limits and report shape
- a short question list about box maths lives in FAQ.md
- per version differences are logged in CHANGELOG.md
- worked inputs with their outputs appear in EXAMPLES.md
- downloads and wiki notes are hosted with the gomyx/jihum project

## Reasons for it

One might suppose nothing is left to do here. That is wrong, because measuring across a globe breaks ordinary planar maths and calls for haversine estimates, and two coordinate systems, web mercator and WGS84, produce similar looking figures that must never be mixed.

## Installation

```sh
cd jihum && python3 -m pip install --no-deps .
```

The whole program is a single module built on the standard library. Python older than 3.10 is unsupported.

## Invocation

```sh
python3 -m jihum parcels.geojson
```

Calling it from Python:

```python
import main, sys

sys.exit(main.run(['parcels.geojson', '--format', 'ndjson']))
```

It finishes with status 0 when nothing is amiss, status 1 when there are findings, and status 2 if reading fails.

## Command switches

| Option | Behaviour |
|---|---|
| `--silent` | produce no text, only an exit status |
| `--limit N` | consider at most the first N positions |
| `--fail-fast` | end the run at the initial problem |

## Problems it reports

- Text in degree, minute and second style follows no single set of symbols.
- Arrays in GeoJSON list the easting before the northing, unlike typical map captions.
- Under RFC 7946, whether a polygon ring turns one way or the other is significant.

## Common queries

**Is it usable inside scripted chains?**
Yes, that is the main reason it exists. Inspect the status it returns or parse its JSON lines.

**Do results come in a fixed sequence?**
They are arranged by input location, with the rule's name as the secondary key.

**Why was it kept to one module?**
Vendoring stays trivial and a reviewer can finish it in a sitting.


## Current shortcomings

Mainstream formats are understood, while unusual variants get labelled as unrecognised.

## Contributing

Attach a reproducing input to your patch and review goes quickly.

## Background for map points

Shortest paths over a round planet differ from straight lines, so haversine serves as the normal shortcut. Mistaking mercator metres or degrees for WGS84 values is easy because they resemble each other. Sexagesimal angle strings turn up with all sorts of punctuation. Order in the file format is longitude then latitude, contrary to common speech. The ring direction rule comes from the 7946 revision of GeoJSON. Shapes spanning the antimeridian cannot be handled like ordinary ones.

## What the report looks like

```
[correct this] jihum position 1: shortest paths over a round planet differ from straight lines, so haversine serves as the normal shortcut
[correct this] jihum position 2: mistaking mercator metres or degrees for WGS84 values is easy because they resemble each other
[for info] jihum position 3: sexagesimal angle strings turn up with all sorts of punctuation
[correct this] jihum position 4: order in the file format is longitude then latitude, contrary to common speech
[correct this] jihum position 5: the ring direction rule comes from the 7946 revision of GeoJSON
```

## Verification

Rules are guarded by example files, each with a saved report that must match exactly. Any corrected bug leaves an example behind.

## Design decisions

Reports travel on stdout whereas the program's own error chatter uses stderr. Tolerance is opt in through command switches, never the default. No configuration document exists because switches cover everything.

## Release notes

- v0.1.0 marks the debut.
