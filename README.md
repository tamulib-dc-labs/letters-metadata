# Letters Metadata Editor

Static, GitHub-hosted web app for reviewing and editing transcribed letters.
Edits are committed back to GitHub as **pull requests** so a reviewer can
approve and merge — no server, no backend.

## Repo layout

```
.
└── website/              ← deploy this folder via GitHub Pages
    ├── index.html
    ├── app.jsx, github.jsx, settings.jsx, transcribe.jsx, metadata.jsx
    ├── styles.css
    └── letters/
        ├── letter_002/
        │   ├── final.json
        │   └── images/page_01.jpg, …
        └── letter_003/
            └── …
```

The editor auto-discovers all `letter_*` subfolders inside `website/letters/`
via the GitHub API — no manifest file to maintain.

## Hosting on GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/website`
3. Save. After ~1 minute the site is live at
   `https://<owner>.github.io/<repo>/`.

## First-run sign-in

When you open the site, you'll see a one-time **Connect to GitHub** screen.

### Personal Access Token (works on Pages out of the box)

1. Create a fine-grained PAT at
   <https://github.com/settings/personal-access-tokens>.
2. **Repository access:** Only select repositories → this repo.
3. **Permissions:** _Contents_ = Read & write, _Pull requests_ = Read & write.
4. Paste it into the editor. The token is stored in this browser's
   `localStorage` — only paste on a machine you trust.

### OAuth Device Flow (nicer UX, needs setup)

GitHub's OAuth token endpoint doesn't expose CORS, so the editor needs:

- A registered **OAuth App** (Settings → Developer settings → OAuth Apps).
  Copy its Client ID.
- A small **CORS proxy** that forwards `POST /device/code` and
  `POST /oauth/access_token` to `https://github.com/login/...`. A 30-line
  Cloudflare Worker is enough.

Paste the Client ID and proxy URL into the OAuth panel; the editor handles the
rest.

You can change repo, branch, or token later from the GitHub chip in the
top-right of the toolbar.

## Editing & saving

The app shows two tabs:

- **Transcribe** — page image on the left with word-level bounding boxes;
  transcript text on the right. Hovering the text highlights the matching box,
  and vice versa. Word text is editable in place.
- **Metadata** — form editor for everything in `metadata`.

Click **Save → Open PR**. The editor:

1. Refetches the file on the base branch to check for remote changes.
2. Creates a branch named `edit/<letter_id>/<your-login>-<timestamp>`.
3. Commits the updated `final.json` to that branch.
4. Opens a pull request against the base branch.
5. Shows you the PR link in the toolbar.

A reviewer merges the PR; GitHub Pages rebuilds; the change is live.

## Real-time awareness of remote edits

While the page is open the editor polls GitHub every 30 seconds for new
commits touching the current letter. If someone else's edit is merged, a
yellow **"This letter was updated on GitHub"** banner appears with a Reload
button.

## Adding a letter

1. Add a new folder under `website/letters/` named `letter_xxx`.
2. Inside it, place:
   - `final.json` — same shape as `letter_002/final.json`
   - `images/page_01.jpg`, `page_02.jpg`, … — one image per page
3. Commit + push. The editor lists it automatically — **no manifest update needed**.
