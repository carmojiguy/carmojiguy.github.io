# Cleo package — G&M Appraisal Center

This folder is the handoff from the live Appraisal Center (https://carmojiguy.github.io/) to Cleo, so she can build Appraise natively into the G&M dealer OS.

| Path | What it is |
|------|------------|
| [CLEO_PROMPT.md](CLEO_PROMPT.md) | Paste-ready instructions in Shawn’s voice. She replies with a plan before coding. |
| [shots/SHOTS.md](shots/SHOTS.md) | The 12-shot appraisal walk and the 32-shot website set, with staging notes. |
| [shots/appraisal/](shots/appraisal/) | Overlay images for the appraisal walk, in shoot order. |
| [shots/website/](shots/website/) | Overlay images for the website set. |
| [shots/pose-stand-here.jpg](shots/pose-stand-here.jpg) | The “stand here” example for the first three-quarter shot. |
| [reference/](reference/) | A self-contained copy of the cleaned app, its guides, and the API routes it already posts to. |

No secrets are in this folder. Twilio, Google client secret, and refresh tokens stay in the host’s environment, not in git.

There is no big Cadillac catalog set in this repo. `shots/SHOTS.md` says so and defines the set we actually shoot.
