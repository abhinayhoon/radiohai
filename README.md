# Radiohai

[Open the radio](https://radiohai.abhinayps.me/)

Radiohai is a browser radio built around a three-position dial. Choose a frequency to switch the playlist and the room around it.

| Preset | Station |
| --- | --- |
| 90.4 | सैलून |
| 98.6 | ट्रक |
| 104.8 | ग़ज़लें |

## Run locally

Run `python3 -m http.server 8000` from the repository root and open [localhost:8000](http://localhost:8000/). Serving from the root keeps the site's root-relative asset paths working. Select a frequency and press play if your browser requires a user interaction before playing audio.

## Source

The [page structure](index.html) defines the dial and player controls. [Styles](style.css) handle the station-specific visuals and responsive layout. No build step is required. The live deployment uses Vercel Analytics. Local playback does not require that service.
