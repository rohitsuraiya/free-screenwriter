# Free Screenwriter

A free, open-source screenwriting web app. **Every feature is free for everyone** — there is no premium tier, no trial and no locked tools.

Live site: https://rohitsuraiya.github.io/free-screenwriter/
Repository: https://github.com/rohitsuraiya/free-screenwriter

## Features (all free)

- Unlimited projects — create, rename, duplicate and delete
- Templates: feature film, short film, TV episode, stage play, audio drama / podcast, and comic
- Industry screenplay formatting: scene headings, action, character, dialogue, parentheticals, transitions, centered text
- Keyboard flow: **Enter** for the next element, **Tab** to change element type
- Character and location autocomplete suggestions from your own script
- Index-card outline board generated from scenes, with editable card notes
- Characters panel auto-extracted from cues, with dialogue line and word counts
- Notes and comments per project
- Revision snapshots: save named snapshots, restore (with a safety copy), delete
- Find and replace across the script
- Title page fields — author, contact, draft date — included in print and exports
- Share by link: the script is encoded in the URL hash; opening the link loads it as a new project
- Light and dark editor themes
- Word count, page count and runtime estimate (about one page per minute)
- Export to `.txt`, Fountain (`.fountain`), standalone HTML, and JSON backup
- Import `.txt`, Fountain and JSON files
- Print / Save as PDF with a title page
- Auto-save in the browser (localStorage)
- Works on phone, tablet and desktop
- No account, no watermark, no page limit, no external dependencies — one static HTML file

## Production suite (also free)

- **Breakdown** — auto-generated scene table (INT/EXT, location, day/night, characters, page estimate) with editable props/notes and CSV export
- **Visualize** — storyboard / shot list per scene with shot size and camera movement
- **Plan** — shooting schedule with reorder, shoot days, location grouping and CSV export
- **Shoot** — call sheet generator with print and txt/HTML export
- Scene numbering toggle, print header/footer and optional print watermark

## Pricing

| Plan | Price | Features |
| --- | --- | --- |
| Free | $0 forever | All features |
| Premium | $0 | Same as Free — everything is already unlocked |

## Run it

Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Publish with GitHub Pages

In this repository: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save.**
The site will be public at `https://<username>.github.io/free-screenwriter/`.

## License

MIT — see [LICENSE](LICENSE).

> Free Screenwriter is an original project with original code, branding and design. It is not affiliated with WriterDuet.
