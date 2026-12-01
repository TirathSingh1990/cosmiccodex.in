# CosmicCodex — publish-ready test package

## Included
- Responsive multi-page website and shared styling/scripts
- Three playable games: Bubble Shooter, Dirt Bike Rush, Tilt Maze
- Game catalogue (`games-data.json`) and featured slider configuration (`featured-data.json`)
- Separate thumbnail and featured-image fields
- Category pages, About, Contact, Privacy Policy and Terms pages
- Admin catalogue editor (local export only)
- `noindex, nofollow` meta tag on all site HTML pages, including game source files

## Upload
Upload the *contents* of this folder to the document root of your website (the folder that currently contains your live `index.html`). Preserve the directory structure. Do not upload the outer ZIP as a file and expect the website to unpack it.

The homepage is `index.html`. Test:
- `/`
- `/games.html`
- `/categories.html`
- `/games/bubble-shooter.html`
- `/games/dirt-bike-rush.html`
- `/games/tilt-maze.html`
- `/about.html`, `/contact.html`, `/privacy-policy.html`, `/terms.html`

## Important before public launch
1. `noindex, nofollow` is intentionally present for testing. Remove it from every HTML page only when ready for indexing. Do not block crawling in robots.txt while you want Google to read this directive.
2. Replace the placeholder email in `contact.html` with a real monitored address.
3. Review and customize the Privacy Policy and Terms so they accurately describe your real hosting, analytics, cookies, advertising, games and data practices.
4. This package has ad placement hooks but does not contain an AdSense publisher code or claim approval. Empty ad areas remain hidden. Add the actual AdSense script and approved ad-unit code only after your publisher account is ready, following Google's current policies.
5. The admin tool is a local catalogue editor/exporter, not an authenticated automatic publishing system. Do not expose a GitHub personal access token in browser code. Automatic publishing requires a secure server-side service (for example, a Cloudflare Worker with a GitHub token stored as a Worker secret) and configuration for your chosen hosting provider.
6. Static game HTML is stored in `game-files/` and loaded by wrappers in `games/`. If you add a game manually, also add its metadata to `games-data.json` and its wrapper/raw HTML file.

## Current games
- Bubble Shooter
- Dirt Bike Rush
- Tilt Maze

Goat & Tiger and Brick Hole Puzzle are not included because their actual current HTML source files were not available in the source files used for this build. Add them later through the admin workflow when you have their HTML files.

## Hosting note
Use a host whose terms permit commercial websites and advertising. A GitHub repository can remain your source-code repository; check the current terms of your actual production host before monetizing.
