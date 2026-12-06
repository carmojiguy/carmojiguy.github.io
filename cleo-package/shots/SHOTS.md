# Guided photo sets

These are the sets the live Appraisal Center already walks. The green pictures are **overlays**, not photos of a customer’s car. They sit on top of the camera so the person lines the real vehicle up with the shape.

There is **no “big Cadillac” photo set** in this repository. A search of the Appraisal Center, including `photos/`, `ghosts/`, and the older capture notes, did not turn up a Cadillac catalog shoot. The exterior overlays are a classic sedan wireframe. Detail shots are green line drawings. The only real sample vehicle photos in the repo are five Toyota RAV4 frames under `reference/photos/test-rav4/` (front, side, rear, dash, interior). If the dealer OS already has a Cadillac (or any other) master set, use those as the *example photo* beside each step and keep the angles below. Do not invent a Cadillac set.

## How a shot must be staged (every set)

- Same place, same background, for the whole set. Vehicle washed. Plates off if this is a website set.
- No people, no clutter, nothing personal in the cabin or in the glass.
- Exterior camera at headlight / taillight height, except the high three-quarter (shot 9 on the website set).
- Wheels straight unless the step says otherwise.
- Lights on for light close-ups and for any shot where the lamps should read.
- Interior lights on. No flash inside.
- Phone landscape. Hold still. Fill the frame the way the overlay shows.

## A. Appraisal walk — 12 shots, shoot in this order

Used when we are appraising a trade or a car we are buying. Files live in `shots/appraisal/`.

| # | Id | Label | Overlay | How to stand |
|---|----|--------|---------|--------------|
| 1 | `qfront` | 3/4 front, driver side (main) | `01-three-quarter-front-driver.png` | About 6 feet off the front corner. Phone at headlight height. Wheels straight. Lights on. |
| 2 | `front` | Front, straight on | `02-front.png` | Dead centre on the nose. Whole vehicle in frame. |
| 3 | `driver` | Driver side | `03-driver-side.png` | Square to the driver side, far enough to see both bumpers. |
| 4 | `qrear_drv` | 3/4 rear, driver side | `04-three-quarter-rear-driver.png` | About 6 feet off the rear corner, driver side. Phone at taillight height. |
| 5 | `rear` | Rear, straight on | `05-rear.png` | Dead centre on the tail. Lights on. |
| 6 | `qrear_pass` | 3/4 rear, passenger side | `06-three-quarter-rear-passenger.png` | About 6 feet off the rear corner, passenger side. Use this file. Do not mirror the driver overlay. |
| 7 | `pass` | Passenger side | `07-passenger-side.png` | Square to the passenger side, same distance as the driver side. |
| 8 | `qfront_pass` | 3/4 front, passenger side | `08-three-quarter-front-passenger.png` | About 6 feet off the front corner, passenger side. |
| 9 | `dash` | Dashboard | `09-dashboard.png` | From the back seat. Full dash. Engine on if you can, so the kilometres show. |
| 10 | `console` | Centre console | `10-console.png` | Straight down on the console and shifter. Clear the seats. |
| 11 | `tire` | Tire tread | `11-tire.png` | Close on the tread of one front tire. |
| 12 | `interior` | Driver door open | `12-driver-interior.png` | Door open. Seat, panel, and sill. Interior lights on. No flash. |

`shots/pose-stand-here.jpg` is the human example for shot 1: person standing off the front corner, phone up, vehicle in the frame.

Damage is optional and comes after the walk. Same angles. First tap records what they say. Second tap takes the picture and stamps a short line on it. Skip damage when the car is clean.

## B. Website catalog — 32 shots

This is the professional set already used by “Post vehicle to website”. It is 32 frames, not 25. Treat 32 as the standard unless you find a real master set in the dealer OS and I agree to shorten it. Shoot in **capture order** (you walk the car once). Save and publish in **publish order**.

Truck swap: shot 23 becomes “bed from the side”, shot 28 “bed and tailgate”, shot 29 “bed liner and hitch”.
Van swap: shot 26 becomes “sliding door open”, shot 27 “third row”.

### Capture order (the order the phone walks)

| Step | Id | Publish # | Section | Label | Guide |
|------|----|-----------|---------|--------|--------|
| 1 | `qfront` | 1 | Exterior | Front three-quarter, driver side. **Main image.** | `qfront.png` |
| 2 | `roof` | 9 | Exterior | Front three-quarter from above | `roof.svg` |
| 3 | `headlight` | 13 | Exterior | Headlight, lights on | `headlight.svg` |
| 4 | `wheel` | 11 | Exterior | Front driver-side wheel and rim | `wheel.svg` |
| 5 | `tire` | 12 | Exterior | Tire tread, close-up | `tire.png` |
| 6 | `driver` | 2 | Exterior | Driver side, straight on | `driver.png` |
| 7 | `qrear_drv` | 3 | Exterior | Rear three-quarter, driver side | `qrear.png` |
| 8 | `taillight` | 14 | Exterior | Taillight, lights on | `taillight.svg` |
| 9 | `rear` | 4 | Exterior | Rear, straight on | `rear.png` |
| 10 | `badge` | 10 | Exterior | Rear badge and trim name | `badge.svg` |
| 11 | `qrear_pass` | 5 | Exterior | Rear three-quarter, passenger side | `qrear_pass.png` |
| 12 | `pass` | 6 | Exterior | Passenger side, straight on | `pass.png` |
| 13 | `qfront_pass` | 7 | Exterior | Front three-quarter, passenger side | `qfront_pass.png` |
| 14 | `front` | 8 | Exterior | Front, straight on | `front.png` |
| 15 | `engine` | 30 | Exterior | Engine bay, hood open | `engine.svg` |
| 16 | `jamb` | 31 | Interior | Door-jamb sticker, VIN and tire info readable | `jamb.svg` |
| 17 | `interior` | 15 | Interior | Driver door open: seat, panel, sill | `door.png` |
| 18 | `gauges` | 17 | Interior | Gauge cluster, engine on, mileage visible | `gauges.svg` |
| 19 | `steering` | 18 | Interior | Steering wheel and controls | `steering.svg` |
| 20 | `screen` | 19 | Interior | Infotainment on | `screen.svg` |
| 21 | `backup` | 20 | Interior | Backup camera view on the screen | `backup.svg` |
| 22 | `console` | 21 | Interior | Centre console and shifter | `console.png` |
| 23 | `climate` | 22 | Interior | Climate controls and heated seats | `climate.svg` |
| 24 | `sunroof` | 23 | Interior | Sunroof from inside, open. Truck: bed from the side (`bedside.svg`) | `sunroof.svg` |
| 25 | `headliner` | 25 | Interior | Headliner and overhead console | `headliner.svg` |
| 26 | `rearseat` | 26 | Interior | Rear seats from the rear door. Van: sliding door open (`sliding.svg`) | `rearseat.svg` |
| 27 | `legroom` | 27 | Interior | Rear legroom. Van: third row (`thirdrow.svg`) | `legroom.svg` |
| 28 | `dash` | 16 | Interior | Full dashboard from the back seat | `dash.png` |
| 29 | `passeat` | 24 | Interior | Front passenger seat from the passenger door | `passeat.svg` |
| 30 | `cargo` | 28 | Interior | Trunk or cargo open and empty. Truck: bed and tailgate (`bedtail.svg`) | `cargo.svg` |
| 31 | `folded` | 29 | Interior | Seats folded. Truck: bed liner and hitch (`bedhitch.svg`) | `folded.svg` |
| 32 | `keys` | 32 | Interior | All keys, fobs, manuals, service records | `keys.svg` |

### Publish order

1 front 3/4 driver, 2 driver side, 3 rear 3/4 driver, 4 rear, 5 rear 3/4 passenger, 6 passenger side, 7 front 3/4 passenger, 8 front straight, 9 high 3/4, 10 badge, 11 wheel, 12 tread, 13 headlight, 14 taillight, 15 door open, 16 dash, 17 gauges, 18 steering, 19 screen, 20 backup camera, 21 console, 22 climate, 23 sunroof (or bed side), 24 passenger seat, 25 headliner, 26 rear seat (or sliding door), 27 legroom (or third row), 28 cargo (or bed/tailgate), 29 folded (or hitch), 30 engine, 31 jamb sticker, 32 keys.

Extras and damage close-ups go **after** shot 32. They do not renumber the standard set.

## Overlay rules

- Passenger-side PNGs are already the passenger side. Do not flip them.
- The driver-side rear three-quarter (`qrear.png`) is the driver side. Do not flip it.
- If an overlay fails to load, fall back to the same relative path, then to `https://carmojiguy.github.io/ghosts/…`.
- Show the overlay on a dark well in the shot list so the green line reads. On the camera it must be transparent over the live picture, not a solid green card.
