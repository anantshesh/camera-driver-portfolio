# Camera Driver Portfolio

My learning notes, hands-on projects and progress log while moving from camera software
(ADAS, QNX/Qualcomm) into Linux camera driver and sensor bring-up work.

Live site: `https://anantshesh.github.io/camera-driver-portfolio/` (after setup)

## One-time setup

1. Create an empty GitHub repo named `camera-driver-portfolio` (public).
2. Replace `anantshesh` in `mkdocs.yml` and this README.
3. Push this folder to the `main` branch:
   ```bash
   git init -b main
   git add .
   git commit -m "Initial portfolio site"
   git remote add origin https://github.com/anantshesh/camera-driver-portfolio.git
   git push -u origin main
   ```
4. Wait for the **Deploy site** action to finish (Actions tab). It creates a `gh-pages` branch.
5. In the repo: **Settings > Pages > Source: Deploy from a branch > `gh-pages` / root**.
6. Your site is live within a minute or two.

## Preview locally

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve        # http://127.0.0.1:8000
```

## Adding content

| What | Where | Template |
|------|-------|----------|
| Concept note | `docs/notes/<topic>.md`, then add to `nav` in `mkdocs.yml` | `templates/note.md` |
| Project write-up | `docs/projects/<name>.md`, then add to `nav` | `templates/project.md` |
| Weekly log | append to `docs/progress/index.md` | `templates/weekly-log.md` |
| Images / videos | `docs/assets/<topic>/` | |

Every push to `main` redeploys automatically.

## Rules I follow

- Nothing proprietary from my employer or past employers goes on this site. Concepts only.
- I write rough notes first, then refine them, and I must be able to explain every page unaided.
- `CONTEXT.md` is pasted into new Claude chats so work continues without re-explaining.
