# Podcast Radio

Single-page podcast radio. Static site - no build step, no server, no API keys.
Audio streams directly from each podcast publisher's feed.

## Deploy on Vercel
Option A (drag and drop): unzip, then drag the unzipped folder onto vercel.com/new (or use `vercel deploy` in the folder).
Option B (CLI): `npm i -g vercel`, then in this folder run `vercel --prod`.
Framework preset: Other. Build command: none. Output directory: . (root)

## Custom domain
Vercel project -> Settings -> Domains -> add your domain and follow the DNS instructions.

## Notes
- index.html is fully self-contained (episode pool baked in).
- To refresh episodes/stations, ask Menaka for a new bundle and redeploy.
- For background play on iPhone: open in Safari, Share -> Add to Home Screen.
