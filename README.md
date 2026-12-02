# Who Votes in Nepal? Final presentation

One self-contained file: `index.html`. All data and charts are inside it. It only needs the internet for the fonts, and falls back to system fonts offline.

## Presenting

The slides sit across one big map of Nepal. Moving to the next slide pans the camera smoothly across the map to it, like panning a game map. A dotted route links them in order.

| Key or action | Does |
|---|---|
| → or Space or Page Down | Next step or slide |
| ← or Page Up | Back |
| Drag, or two-finger swipe | Pan freely; a flick keeps gliding |
| Pinch or Ctrl + scroll | Zoom out and in |
| O | See the whole map; click a slide to fly there |
| Mini map, top right | Click a square to jump |
| N | Speaker notes and timer |
| F | Fullscreen |

After you pan around, → glides you back to where you were and carries on. Chart slides build in steps (the dots under the text show how many). Hover any chart for exact numbers.

## Before the talk

Open `index.html` in a text editor, search for `REPO_LINK`, and put your GitHub repo link between the quotes. It shows on the last slide.

## Hosting on GitHub Pages

1. Create a new public repository on GitHub, e.g. `nepal-turnout`.
2. Click **Add file > Upload files**, drop in `index.html`, and commit.
3. Go to **Settings > Pages**. Under Source pick **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. After a minute the deck is live at `https://<your-username>.github.io/nepal-turnout/`.

## Other option: Netlify Drop

Go to app.netlify.com/drop and drag the folder with `index.html` onto the page. You get a link right away.
