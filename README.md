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
- Export to `.txt`, Fountain (`.fountain`), Final Draft (`.fdx`), standalone HTML, and JSON backup
- Import `.txt`, Fountain, JSON, Final Draft (`.fdx`) and HTML files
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

## Document-editor feel (also free)

- Word-style **ribbon toolbar** with grouped buttons and shortcut hints: File (New, Open/Import, Save/Export, Print/PDF, Share), Edit (Undo, Redo, Find & Replace, Select all), Format (Bold, Italic, Underline, Strikethrough, UPPERCASE, alignment), Element (Scene → Centered), Insert (new scene, character cue, CUT TO:, note) and View (zoom, dark mode, focus mode, fullscreen, shortcuts)
- **Create Project opens a whole new browser tab** with a fresh blank project (template included), like a new document window; popup-blocked browsers fall back to creating it in the same tab. In-app **document tabs** above the workspace switch between open projects; closing a tab keeps the project
- **Fast keyboard shortcuts** — Enter for next element, Tab to change type, `Alt+1–7` for element types, `Ctrl+Enter` new scene, `Ctrl+B/I/U` formatting, `Ctrl+Z/Y` undo/redo, `Ctrl+S` save/export, `Ctrl+P` print, `Ctrl+F/H` find & replace, `Ctrl+Shift+N` new project in a new tab, `Ctrl+D` duplicate, `?` opens the shortcuts panel (Cmd works instead of Ctrl on Mac)
- Rich formatting (bold/italic/underline/strikethrough/alignment) is saved with the project; pasted text is cleaned to plain text and only safe formatting tags are kept
- Ruler (inch/cm), visual page-break spacing, document title in the app bar, and a status bar with page count, word count, language and a zoom slider (zoom is remembered)
- Focus mode hides the side panels; projects created in another tab sync in when you are not typing

## Languages, reports, beats & statistics (also free)

- **Indian & international language typing** — language selector for English, Hindi, Hinglish, Tamil, Telugu, Kannada, Malayalam, Bengali, Marathi, Punjabi, Gujarati and Urdu; sets the editor language, right-to-left direction for Urdu, and Indic font fallbacks for your keyboard/IME
- **Hinglish → Hindi helper** — type Roman Hindi (e.g. "mera naam Rohit hai"), preview the Devanagari, and insert it into the script or copy it
- **Final Draft FDX import and export** — scene headings, action, character, dialogue, parentheticals and transitions map to FDX paragraph types; **HTML script import** reads screenplay HTML (including this app's own HTML export)
- **Character report** — scenes, dialogue lines/words, first/last scene per character, with CSV and HTML export
- **Location report** — scenes per location with INT/EXT, day/night and characters, with CSV and HTML export
- **Character notes** in the Characters panel and **scene notes** surfaced in the outline and on index cards, saved per project
- **Story beats** — Three-Act, eight-beat and Hero's Journey (generic) templates; assign beats to scenes/cards and review the beat sheet, saved per project
- **Statistics report** — dialogue vs action share, scene-length chart, character speaking share, location count and estimated runtime by thirds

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

> Free Screenwriter is an original project with original code, branding and design. It is not affiliated with WriterDuet, StudioBinder, Microsoft or Scrite. Language, report, beat and statistics features are original implementations of general screenwriting ideas.
