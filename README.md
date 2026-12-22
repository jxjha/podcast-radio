# Podcast Radio

Janmesh's dial. A single page podcast radio built from taste, not an algorithm.

Live: https://podcast-radio.vercel.app

Instead of recommending episodes to friends one by one, Janmesh curated the
shows he actually listens to into a radio. Press play. The radio picks the
episode and drops you at a fresh topic. Every creator is credited in the app,
the artwork links out to the show, and audio streams directly from each
publisher's own feed. Nothing is hosted or re-uploaded here.

## Stations

Seven presets, 23 shows, 893 long form episodes baked into the page.

| Preset | Frequency | Shows |
| --- | --- | --- |
| All Stations | 87.5 | All 23 shows |
| The Deep End | 91.1 | Lex Fridman Podcast, Joe Rogan Experience, Prakhar Gupta PGX |
| Desi Longform | 94.3 | Dostcast, Ranveer TRS, WTF by Nikhil Kamath |
| Comedy Chaos | 98.7 | Theo Von This Past Weekend, Untriggered with AminJaz, The Internet Said So, You Should Know Podcast |
| Mind & Cinema | 103.5 | Jay Shetty On Purpose, Chalchitra Talks |
| Tech & Startups | 105.7 | Acquired, 20VC, All-In, BG2 Pod, Dwarkesh Podcast, Lenny's Podcast |
| Philosophy | 107.5 | From First Principles (FFPod), Philosophize This!, The Partially Examined Life, Very Bad Wizards, Making Sense |

## How it works

- Chapter hopping. When an episode starts, playback jumps to a random chapter
  or topic start when chapter data exists, so you land as a new topic is being
  introduced. Without chapters it jumps to a random point in the episode.
  Sponsor chapters are skipped. The TOPIC button hops again inside the same
  episode. SCAN picks a random next episode.
- Weighting. Selection is two stage: pick a show by weight, then an episode
  uniformly inside it, so a huge back catalogue does not swamp the dial.
  Janmesh's favourites (Prakhar Gupta PGX, Untriggered, Dostcast, You Should
  Know Podcast and From First Principles) carry 3x weight. The Tech and
  Philosophy stations have no other favourites, by his choice.
- The tuner knob drags or arrow keys between stations. Pressing its centre
  saves the current episode (show, title, timestamp) to a saved list in the
  programme guide; pressing again unsaves. The big red button is play/pause.
  The eye icon shuffles between seven tactile chassis
  finishes: Iron, Sage, Arctic, Desert, Steel, Walnut and Milspec.
- Background playback uses the Media Session API for lock screen controls.
  On iPhone, open the site in Safari and use Share, then Add to Home Screen,
  for the best background behaviour.
- The programme guide lists every show with credit and a link out. The INFO
  button explains the radio in Janmesh's words: snippets from his favourite
  podcasters, the stations, the controls and the home screen tip.
- FM static. A generated WebAudio hiss sits very low under the voices and
  rises while scanning, changing station or hopping topic, then settles as
  the new snippet starts. It is silent when paused, capped well below speech,
  and can be turned off in INFO. The choice is remembered on the device.
- Tapping the LCD screen (show name and episode title) opens the podcast.
  The spectrum runs full width where the thumbnail tile used to be.

## Stack

One self contained `index.html` (about 2 MB). Plain HTML, CSS and vanilla
JavaScript. No build step, no server, no API keys, no accounts. Episode data,
cover art, the favicon and the web app manifest are inlined, so the page works
as a single file. Fonts load from Google Fonts. Audio streams from publisher
feeds at play time, so listening counts for the creators.

`vercel.json` only sets clean URLs and a must-revalidate cache header.

## Run it

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy

Production is the Vercel project `podcast-radio` at
https://podcast-radio.vercel.app. The project is not git linked, so pushing
to `main` on GitHub (`jxjha/podcast-radio`) does not deploy by itself. After
pushing, create a production deployment for the existing `podcast-radio`
project from the `main` branch (Vercel dashboard, or the Vercel API
create-deployment call with a GitHub git source), or link the repository in
the project settings first if you want pushes to deploy automatically.
Framework preset: Other. Build command: none. Output directory: the
repository root.

To refresh episodes or stations, the episode pool inside `index.html` needs a
new bundle. There is no live feed fetching in the page, by design.

## Honest limits

- WhatsApp and Instagram in-app browsers can stop playback when you switch
  away. A page cannot force an external open, so the banner gives the real
  menu steps (open in external browser) plus a copy link button. In Safari
  on iOS, a dismissible hint explains Share, then Add to Home Screen, to use
  it as an app.
- Real Safari background playback on a physical iPhone is still being tested.
  Lock screen controls are wired up, but treat background play as best effort
  until that test passes.
- Episode data is a snapshot. New episodes appear only when the bundle is
  refreshed and redeployed.
- Chapter hopping depends on publisher chapter data. Shows without chapters
  fall back to a random jump, which can land mid sentence.
- First tuning can be slow on a weak connection, since audio streams from the
  publisher and some feeds are large files.
