# Rrit Chakraborty: Content Lead, Bengaluru

A one-page site with no build step and no frameworks. Fonts (Fraunces and DM Sans, SIL Open Font License) are bundled in `fonts/`.

## Put it online with GitHub Pages

1. On github.com, click **New** (or the + at the top right, then **New repository**).
2. Fill in the form:
   - **Owner:** your account
   - **Repository name:** `dineout-notes` (this becomes part of the link)
   - **Description:** leave blank, or "Content Lead, Bengaluru: assignment answers"
   - **Visibility:** Public (free accounts need this for Pages)
   - **Add README:** Off
   - **Add .gitignore:** None
   - **Add license:** None
3. Click **Create repository**.
4. On the empty repo page, click **uploading an existing file**.
5. Drag in everything from this folder: `index.html`, `README.md`, `.nojekyll`, and the `fonts`, `images` and `videos` folders. Click **Commit changes**.
   - `.nojekyll` is hidden. On a Mac, press Cmd + Shift + . in Finder to show it. On Windows, turn on View → Hidden items.
6. Go to **Settings → Pages**. Under Build and deployment, set **Source: Deploy from a branch**, then **Branch: main** and **/(root)**. Click **Save**.
7. Wait a minute or two, then refresh. The link appears at the top: `https://<your-username>.github.io/dineout-notes/`.
8. Open it in an incognito window before you send it.

## Add your links and videos

Open `index.html` and find the block called **EDIT THESE** near the bottom.

```js
const LINKS = { doc: "https://docs.google.com/…", drive: "https://drive.google.com/…" };
const VIDEOS = ["", "", ""];
```

Each `VIDEOS` slot is one phone, in order: biryani, bars, coffee. Paste a Drive share link set to "Anyone with the link can view", or a file path like `videos/1-biryani.mp4`. GitHub refuses files over 100 MB.

To edit on GitHub itself, open `index.html` in the repo, click the pencil icon, make the change, and commit.

## Take the scripts down after recording

The scripts under answer 4 are working drafts. Delete two blocks in `index.html`:

1. The HTML block that starts with `<!-- VIDEO SCRIPTS:` (the `<div id="vscripts">` section).
2. The script block between `/* ===== VIDEO SCRIPTS` and `/* ===== END VIDEO SCRIPTS ===== */`.

If you delete only the HTML, the page still works; the script simply finds nothing to draw.

## Good to know

- The page has `noindex`, so search engines are asked not to list it. Anyone with the link can still open it, and the repo itself is public.
- The Instagram and YouTube players load from those sites. If a network blocks them, a card linking to the original shows instead.

## Images
Screenshots live in `images/` as .webp, each linked back to its source and credited in its caption. To swap one, keep the file name or update the `src` in `index.html`.
