# Om Trivedi: personal website

A simple one-page personal site built with plain HTML and CSS. No frameworks, no JavaScript, no build step.

## What is in the folder

```
om-trivedi-site/
├── index.html   the page (name, About Me, LinkedIn and GitHub boxes)
├── style.css    all the styling (colors, font, layout)
└── README.md    this file
```

## Run it on your computer

Pick whichever option is easiest. You need an internet connection the first time so the Fraunces font can load from Google Fonts. Without it the site falls back to Georgia.

### Option 1: just open it (easiest)

1. Unzip the folder if you downloaded a zip.
2. Double-click `index.html`. It opens in your browser.

### Option 2: VS Code with Live Server (auto-refreshes when you edit)

1. Open the folder in VS Code (File, then Open Folder).
2. Install the extension called **Live Server** (by Ritwick Dey).
3. Right-click `index.html` and choose **Open with Live Server**.

### Option 3: a local server from the terminal

If you have Python installed:

```bash
cd om-trivedi-site
python3 -m http.server 8000
```

On Windows, use `python -m http.server 8000` if `python3` is not found.

Then visit http://localhost:8000 in your browser. Press `Ctrl + C` in the terminal to stop it.

If you have Node.js instead:

```bash
cd om-trivedi-site
npx serve
```

## Making changes

- **Text and links:** edit `index.html`. The About Me paragraph is inside `<section class="box">`, and the LinkedIn and GitHub links are the two `<a class="link">` blocks.
- **Colors:** change the values at the top of `style.css` under `:root`. Background is `--bg`, boxes are `--card`, and the accent color (the ¶ symbol, icons and hover outline) is `--accent`.
- **Name size:** change `font-size` under `.name` in `style.css` (currently `22px`).
- **Symbol:** the ¶ lives in `index.html` inside `<span class="mark">`. Swap the character to change it.

## Deploying later

Because the site is just static files, it deploys to Vercel, Netlify or GitHub Pages with no build command. We can set that up next.
