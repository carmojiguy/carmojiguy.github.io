# Reference copy of the cleaned Appraisal Center

This is the app as cleaned in this pull request, copied so it can be read without the rest of the GitHub Pages repo. It is the behaviour to port, not a second site to deploy from here.

## What is here

- `index.html` — the whole desk and the capture flow (one file, on purpose).
- `web-studio.js` — website photo retouch.
- `ghosts/` — camera overlays. Passenger-side PNGs are the real passenger angles.
- `pose-qfront.jpg` — stand-here example.
- `icons/` — G&M mark.
- `photos/test-rav4/` — five real sample frames used by the desk’s test tile. Not a Cadillac set.
- `api/` — the serverless routes the Pages app calls on the Vercel mailer. Environment variable *names* are documented in `api/upload.js`. Values are not in this folder.

`google-client.json` is not copied. The public OAuth client id is already in `index.html`. The client secret is not in the repo.

## Where data goes today

Do not change these on the live site while the dealer OS version is being built.

| What | Where |
|------|--------|
| Trade link | `https://carmojiguy.github.io/?trade=1` with `name`, `from`, `by`, `unit`, `stock` |
| SMS | `POST https://gnm-guest-mailer-shawn-6802.vercel.app/api/upload` body `{kind:"sms", to, text}` |
| Appraisal email packet | same host, `{kind:"send", ...}` with compressed JPEG parts |
| Desk record | `POST /api/incoming` `{kind:"land", item}` on that host |
| Users roster | `GET/POST /api/incoming?kind=users` |
| Full photos on this device | IndexedDB database `inspect-lot` |
| Shared JSON thumbs | inline `data` only if under ~120,000 characters; otherwise the file is in the email, not in the JSON |

That 120k strip is why a picture can vanish on another computer. The dealer OS must store the file and keep the URL on the appraisal.

## Capture behaviour that was tightened

- Passenger overlays use `qfront_pass.png`, `pass.png`, and `qrear_pass.png`. They are not flipped copies of the driver side.
- Shot-list thumbs sit on a dark well so the green guides stay visible.
- The camera coach sentence comes from the shot id. Shutter taps closer than 450ms are ignored so a finger and a click do not take two frames.
- Camera constraints no longer demand a 44.1 kHz microphone. Video-only is the early fallback. **Use a saved photo** opens the library.
- A small JPEG thumb is kept beside the full frame so a later sync can still show a picture.
- Send while offline still keeps the draft. If the user tapped Send with no network, the appraisal sends once when the browser is online again.

GitHub Pages serves `404.html` and `inspect-vehicle.html` as copies of `index.html` so deep links still open the app. Those copies stay in the site root. They are not duplicated again here.
