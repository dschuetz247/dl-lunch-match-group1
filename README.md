# LunchMatch

A terminal-style lunch group finder, rendered as an old CRT monitor. People log in with a name, create lunch groups for a time slot, food and place, and join or leave groups that others have created.

It is a static web page: plain HTML, CSS and JavaScript with no build step, no dependencies and no backend.

> **Note:** all data is stored in the browser's `localStorage`. Groups are only visible to people using the **same browser on the same machine** (for example, a shared kiosk or office screen). There is no server that shares groups between devices.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page markup (monitor frame, terminal, floppy drive) |
| `style.css` | Styling of the monitor and terminal |
| `app.js` | All logic: storage, command parsing, output |
| `design/` | Design mockups of the monitor frame |
| `openspec/specs/` | Specifications of the app's behaviour |

The page loads the VT323 font from Google Fonts; without internet access it falls back to the browser's monospace font.

## Run locally

Open `index.html` directly in a browser — it works from `file://`.

Or serve the folder with any static web server, for example:

```powershell
python -m http.server 8000
```

```powershell
npx serve .
```

Then open <http://localhost:8000> (or the address `serve` prints).

## Deploy

Because the app is just three static files, it can be hosted on any static web host. Upload `index.html`, `style.css` and `app.js` (the other files are optional) to the web root.

### GitHub Pages

1. Push the repository to GitHub.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and the `/ (root)` folder, and save.
4. After a minute the app is live at `https://<user>.github.io/<repository>/`.

### Other hosts

- **Netlify / Vercel / Cloudflare Pages:** create a new site from the repository; leave the build command empty and set the publish directory to the repository root.
- **nginx / Apache / IIS:** copy the files into the server's document root. No special configuration is needed.

## Usage

Click anywhere on the screen to focus the prompt, type a command and press **Enter**.

### Commands

| Command | Description | Example |
| --- | --- | --- |
| `help` | Show all commands | `help` |
| `login <name>` | Log in, or switch user | `login anna` |
| `logout` | Log out | `logout` |
| `whoami` | Show the current user and their group | `whoami` |
| `ls [--food <food>] [--with <name>] [--from HH:MM] [--to HH:MM]` | List today's groups, optionally filtered | `ls --food pizza --from 12:00` |
| `new <HH:MM> <food> <place>` | Create a group and join it | `new 12:30 burger "Five Guys"` |
| `join <id>` | Join a group | `join 2` |
| `leave [<id>]` | Leave a group (default: your current one) | `leave` |
| `clear` | Clear the screen | `clear` |

### Keys

- **↑ / ↓** — browse the command history
- **PgUp / PgDn** — scroll the output one page up or down
- **Any key** — skip the typewriter animation of pending output

### Rules

- **Login:** names are a single word and case-insensitive. Names longer than 20 characters are shortened, with a `01`–`99` suffix if the short name is already taken.
- **Time slots:** times are `HH:MM` in 24-hour format and must be in 15-minute steps (`:00`, `:15`, `:30`, `:45`). Each lunch slot lasts 45 minutes; you cannot create a group for a slot that is already over.
- **Places with spaces** must be put in double quotes, e.g. `"Five Guys"`.
- **One group per person:** creating or joining a group automatically leaves your current one.
- **Empty groups are deleted** when the last member leaves.
- **Group IDs** are always numbered `1..n` without gaps, so IDs can shift when a group is deleted — the app tells you when that happens.
- **Groups last one day:** groups disappear once their slot has ended, and all groups are cleared at midnight.

### Example session

```
> login anna
logged in as anna
> new 12:30 pizza "Luigi's"
created #1 (12:30-13:15 pizza @ Luigi's)
> login ben
logged in as ben
> ls
  ID  TIME         FOOD   PLACE    WHO
  1   12:30-13:15  pizza  Luigi's  anna
> join 1
joined #1 (12:30-13:15 pizza @ Luigi's) -- 2 people
```

## Resetting data

To clear all groups and remembered names, open the browser's DevTools console on the page and run:

```js
localStorage.removeItem("lunchmatch");
localStorage.removeItem("lunchmatch.names");
localStorage.removeItem("lunchmatch.user");
```

The store is also exposed as `window.LunchMatch.store` for inspection from the console.
