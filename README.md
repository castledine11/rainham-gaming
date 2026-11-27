# Rainham Gaming — 29 December 2026

A static, green-and-purple event website for GitHub Pages. No build step or API key is required.

## Event details

- Tuesday 29 December 2026, **12pm–5pm**, UK time (GMT).
- **Rainham Social Club, Rainham, ME8 7PJ**.
- **Entry fee £3**.
- Fundraising for **My Shining Star**.
- Pokémon, Magic: The Gathering and Yu-Gi-Oh! CCGs and trading, plus Beyblade and board games.

The time and venue match the existing repository's event page. The calendar download includes the same details and entry fee. Tournament start times and formats remain to be confirmed.

## Games and tournaments

There are **28 unique game-and-console entries across 10 consoles**. The tournament filter contains 14 games; the general-play filter contains 15. **Killer Instinct (Xbox One) is one entry available in both groups.** The GameCube EO and PlayStation 2 editions of Capcom vs SNK 2 are separate games on their respective consoles.

The console-specific names **Super Bomberman**, **Super Bomberman 2** and **Crash Team Racing Nitro-Fueled** identify the SNES and PS4 editions in the supplied line-up. Wii Sports is now a general-play game; Rocket League and the original Street Fighter 2 have been removed from the available line-up. Street Fighter 2 Turbo and Super Street Fighter 2 are distinct entries.

- Choose an illustrated console, then click a cover to insert a cartridge, disc or game card and load its preview.
- Each game includes its developer, publisher, genre, first release year on that console and a synopsis.
- Filter by tournament, general play or genre. Trophy badges identify tournament games throughout the page.
- The three event cards highlight tournament games; “View all 14 tournament games” opens the complete filtered list.
- Cover images and the Beyond the screen artwork are bundled under `assets/`.

Video previews use the official YouTube player, with creator attribution, sound, pause and eject controls. They start muted and repeat unless reduced motion is enabled. They require an internet connection and an HTTP/HTTPS page; owners' settings, regional restrictions and browser settings can affect playback. The page offers a direct video link and retry option if a preview fails. Videos are embedded, not redistributed.

## Preview locally

Extract the entire ZIP. In the folder containing `index.html`, run:

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000>. On Windows, `python -m http.server 8000` may be the appropriate command. Keep the terminal open while previewing. Opening the HTML directly supports the page and filters, but embedded video playback requires the local server or hosted website.

## Update the existing GitHub repository

Upload the **contents** of the ZIP into the existing folder that contains `index.html`, including the complete `assets` folder. Replace files with matching names. Keep the existing publishing branch, Pages settings and `CNAME` custom-domain file. The package includes the current `CNAME` value.

The deployment files are `index.html`, `styles.css`, `app.js`, `data.js`, `consoles.js`, `credits.html`, `rainham-gaming-29-december.ics`, `.nojekyll`, `CNAME` and `assets/`. This README is optional on the live website.

## Future updates

- `index.html`: event details, tournament highlights and the no-JavaScript list.
- `data.js`: console associations, game details, videos, tournament membership and `generalPlay` flags.
- `consoles.js`: original console illustrations.
- `app.js`: interactions and filters.
- `styles.css`: presentation and responsive layout.
- `credits.html`: artwork sources and video credits.
- `rainham-gaming-29-december.ics`: downloadable event details; keep these consistent with the page.

Release years refer to the first worldwide release on the console shown, not necessarily the UK release or original arcade release. Media sources and ownership credits appear on the credits page.

## Verification

Automated checks passed for all 28 game selections, 10 console stations, seven filters, 14 tournament badges, 15 general-play selections, the entry-fee HTML structure and playback controls using a simulated player. All 32 referenced raster images decoded successfully; local links and calendar details were checked.

The new video IDs returned matching YouTube oEmbed metadata. This checks video metadata and available embed markup, not live playback. Browser preview infrastructure was unavailable during this update, so visual layout and live YouTube playback still need review on the hosted site.

This update is provided as files for upload; it has not been pushed to GitHub or published.
