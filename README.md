# PocketOS: The Multi-Phone Simulator

Five playable pretend phones, ten quests and one HTML file. Swipe, tile, tap and T9 your way from a 2000s keypad brick to a modern glass slab.

**[Play the live demo](https://YOUR-USERNAME.github.io/YOUR-REPO/)** ← replace with your GitHub Pages link

## The phones

| Phone | Style | What to try |
| --- | --- | --- |
| **PearPhone Pro** | Modern glass | Dynamic Pill, Control Center, the *Keep the Secret* chat game |
| **Galactic Ultra** | Do-everything flagship | Edge Panel, split screen, color themes, quick settings shade |
| **Prism Pixel** | Wallpaper-adaptive | Colors read from the wallpaper's pixels, notification shade, *Now Playing* song quiz |
| **Metro Tile** | Type and tiles | Live-flipping tiles you can pin and resize, a sideways-scrolling hub, *Tile Match* |
| **Brick 3310** | Early 2000s keypad | Green LCD, working T9 keys, *Snake*, *T9 Sprint* |

## Features

- **Sandbox:** Messages, Settings, Calculator, Music and a mini-game on every phone, plus Notes, Clock and Weather on the touch phones
- **Compare:** two live phones side by side, with buttons that open the same app on both
- **OS Explorer quests:** ten short challenges, two per phone, each with a badge
- **Sound:** effects and public-domain melodies synthesized with Web Audio, with a mute button
- **Saves itself:** badges, themes, tiles and notes are kept in your browser with `localStorage`
- **Plays anywhere:** scales to desktop and mobile, with touch, mouse and keyboard support

## Controls

| Where | Touch or mouse | Keyboard |
| --- | --- | --- |
| Touch phones | Tap, swipe, drag; hold a Metro tile to edit it | `Esc` goes home; number keys work in Calculator |
| Brick 3310 | Press the keys; swipe the screen in Snake | `0`-`9`, `*`, `#`, arrows, `Enter` to select, `Backspace` to go back |

## Tech stack

- HTML5, CSS3 and vanilla JavaScript in a single `index.html`
- Canvas 2D for the wallpapers and the Brick's 96×72 LCD
- Web Audio API for all sound
- Google Fonts, loaded from the web, with system fonts as a fallback
- No framework, build step, backend or tracking

## Run it locally

Open `index.html` in any modern browser.

## Deploy to GitHub Pages

1. Put `index.html` and `README.md` in the root of a repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. After a minute or so the game is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Credits

The phones are affectionate parodies of familiar design eras. PocketOS is not affiliated with or endorsed by any phone maker.
