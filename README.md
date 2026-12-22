# Podcast Radio

Janmesh's dial. A single page podcast radio built from taste, not an algorithm.

Live: https://podcast-radio.vercel.app

Janmesh's curation of podcasters and topics, for you all. He curated the
shows he actually listens to into a radio. Press play. The radio picks the
episode and drops you at a fresh topic. Every creator is credited in the app,
the artwork links out to the show, and audio streams directly from each
publisher's own feed. Nothing is hosted or re-uploaded here.

## Categories combine

Seven presets, 27 shows, 1,053 long form episodes baked into the page. Every
show carries category tags, and presets toggle: no category lit is All, one
lit is that category, several lit is the intersection, only shows tagged
with every lit category. If a new category would empty the pool, the newest
tap wins: earlier selections drop, oldest first, until a non-empty mix
remains. Valid intersections stay lit together. All clears the mix. Guide
tune-in sets a single station, clearing any mix.

Tags are strict. A show earns one only if most episodes fit the plain
definition:

- Deep: long conversations about ideas, not just long chat.
- Desi: Indian hosts, audience or culture at the centre.
- Comedy: humour is the point, not a side effect.
- Mind: mind, habits, relationships, inner work, craft.
- Tech: technology, startups and building businesses.
- Philosophy: ethics, meaning, mind and the classics. General science is
  Deep and Tech, not Philosophy, so From First Principles sits there.

Episodes wander even when shows do not, so there is a second layer: when
categories are lit, episode and chapter titles are scored against plain
keyword rules per category. A strongly mismatching title, black holes under
Philosophy for example, is avoided when alternatives exist, and matching
episodes weigh more. If nothing matches, the full pool plays. Desi is host
and audience, so it never penalises an episode. No episode is tagged by
hand and nothing is called at runtime.

| Preset | Frequency | Shows tagged |
| --- | --- | --- |
| All Stations | 87.5 | All 27 shows |
| Deep | 91.1 | 10: Lex, Prakhar, Dostcast, Ranveer, Acquired, Dwarkesh, FFPod, Philosophize This!, Partially Examined Life, Making Sense |
| Desi | 94.3 | 9: Prakhar, Dostcast, Ranveer, WTF, Untriggered, Internet Said So, Chalchitra, Cyrus Says, Figuring Out |
| Comedy | 98.7 | 8: Rogan, Theo Von, Untriggered, Internet Said So, You Should Know, Very Bad Wizards, My First Million, Cyrus Says |
| Mind | 103.5 | 6: Jay Shetty, Chalchitra, Lenny, Making Sense, Figuring Out, Diary of a CEO |
| Tech | 105.7 | 12: Lex, WTF, Acquired, 20VC, All-In, BG2, Dwarkesh, Lenny, FFPod, My First Million, Figuring Out, Diary of a CEO |
| Philosophy | 107.5 | 4: Philosophize This!, Partially Examined Life, Very Bad Wizards, Making Sense |

Deep plus Philosophy leaves Philosophize This!, Partially Examined Life and
Making Sense. Comedy plus Tech leaves My First Million. Tech then Philosophy
has no match, so Tech deselects and Philosophy plays alone. Desi plus Comedy
then Tech drops Desi and keeps Comedy plus Tech.

## How it works

- Chapter hopping. When an episode starts, playback jumps to a random chapter
  or topic start when chapter data exists, so you land as a new topic is being
  introduced. Without chapters it jumps to a random point in the episode.
  Sponsor chapters are skipped. The TOPIC button hops again inside the same
  episode. SCAN picks a random next episode.
- Weighting. Selection is two stage: pick a show by weight, then an episode
  uniformly inside it, so a huge back catalogue does not swamp the dial.
  Janmesh's favourites (Prakhar Gupta PGX, Untriggered, Dostcast, You Should
  Know Podcast and From First Principles) carry 3x weight, inside whatever
  pool a category intersection leaves. The Tech and Philosophy categories
  have no other favourites, by his choice.
- The middle wheel seeks inside the current episode; it does not change
  station. Rotation follows the finger tangentially around the centre, so
  pulling the bottom edge right turns it anti-clockwise and pulling the top
  edge right turns it clockwise. A flick keeps spinning with friction, and
  grabbing it stops the spin. One full turn seeks 45 seconds, arrow keys
  seek 10 seconds, and the LCD shows the offset and target timestamp while
  turning. Pressing the wheel centre saves the current episode (show, title,
  timestamp) to a saved list in the programme guide; pressing again unsaves.
  Presets choose categories, SCAN changes podcast, TOPIC hops topic, and the
  big red button is play/pause.
  Listening history (the last 30 snippets, with the timestamp each one
  landed on) also lives in the guide, stored on the device only, so an
  accidental skip can be replayed from where it was left. History entries
  can be removed one by one or cleared all at once.
  The eye icon shuffles between seven tactile chassis
  finishes: Iron, Sage, Arctic, Desert, Steel, Walnut and Milspec.
- Background playback uses the Media Session API for lock screen controls.
  On iPhone, open the site in Safari and use Share, then Add to Home Screen,
  for the best background behaviour.
- The programme guide lists every show with credit. Guide rows show the
  podcast and episode names, with compact replay and remove icon buttons;
  tapping a thumbnail searches YouTube for that show or episode, and an
  Apple Podcasts link sits in each row. The INFO
  button explains the radio in Janmesh's words: snippets from his favourite
  podcasters, the stations, the controls and the home screen tip.
- FM static. A generated WebAudio hiss sits very low under the voices and
  rises only when the podcast changes: scanning to a new episode, or
  changing station or category mix. A TOPIC jump or wheel seek inside the
  same episode gets no swell. It settles as the new snippet starts. It is silent when paused, capped well below speech,
  and can be turned off in INFO. The choice is remembered on the device.
- Playback speed. Long-press the red play bar (550ms) to cycle 1x,
  1.25x, 1.5x, 2x and back to 1x; short press stays play/pause and the
  click after a hold is swallowed. The LCD flashes the rate and keeps a
  small marker while it is not 1x. The choice is remembered on the
  device, reapplied across episode changes, and pitch is preserved
  where the browser supports it. The S key cycles speed on a keyboard.
- Share snippet. The etched share button beside the red play bar sends
  the current moment as a link, and saved and history rows in the Guide
  share too. The link carries the episode and timestamp in the URL
  itself (`?ep=<show>.<episode hash>&t=<seconds>&c=<chapter>`), uses the
  system share sheet where available and copies to the clipboard
  otherwise. Opening it cues that episode at that timestamp with a
  SHARED SNIPPET readout; pressing play starts there, and autoplay only
  happens when the browser policy clearly allows it. An unknown or
  expired episode falls back to the normal radio. No backend, no
  tracking.
- Tapping the LCD screen (show name and episode title) opens the podcast.
- Haptic trial. Only a few touches for now: a light tick at each knob
  detent while seeking, a firmer thump when a station selection snaps in
  or the seek wheel hits an end-stop, and a soft press on the red play
  bar. Android uses the Vibration API. iOS has no vibrate API and
  programmatic switch clicks do not buzz, so transparent native switch
  inputs sit directly over the play bar and preset tiles and the real
  finger toggles them, with the tap forwarded to the control. Wheel
  detents use a programmatic pulse iOS may ignore. Test on iPhone in
  Safari or as a home-screen app; Instagram/WhatsApp webviews may block
  it. Fast knob spins are throttled
  and inertia does not buzz on its own. Reduced-motion defaults it off,
  and INFO has a remembered on/off toggle.
- Text flipper (experiment). A thin brass toggle on a walnut plate sits right of
  the spectrum, with an etched TEXT label and a warm amber pilot light. The
  light comes on and the switch activates only when the current episode
  has a publisher transcript. Off is the default and shows the waves.
  Flip it up and the waves become an analog typewriter transcript screen,
  synced to the voices, current line typed as it is spoken, tap a line to
  jump there. If the next episode has no transcript, the radio returns to
  waves, the light goes off and the switch is inert. Transcript text is
  fetched lazily from the publisher URL in the feed (podcast:transcript),
  never bundled and never invented. Coverage in the current bundle is 165
  of 1,053 episodes: Lenny 40/40, From First Principles 40/40, Diary of a
  CEO 40/40, Dwarkesh 39/40 and Acquired 6/40. Acquired's transcript host
  also sends no CORS header, so those may show the blocked message in the
  browser. The flipper choice is remembered where a transcript exists.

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
