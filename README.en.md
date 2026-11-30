# Moky Create: image / video / novel → AI game

Give your AI coding assistant (Claude Code, Codex, Cursor…) an image, a short video or a story, and it builds a playable AI game with Moky Studio's **standard tier**, accepts it, posts it to the Moky community's New Releases board and submits it for listing.

## Setup

1. Sign in at https://moky.ai/token.html and click “Create token” to get a personal token starting with `mkt_` (valid 30 days, revocable any time).
2. In the terminal where your assistant runs: `export MOKY_TOKEN=mkt_…`. Give the assistant the token — never your password.
3. The account needs Moky Studio Creator access and enough credits: a standard run takes roughly 1,500–2,500 credits and 30–60 minutes.

## Usage

Install this repo as a skill for your assistant and just ask, e.g. “turn this picture into a game and publish it on Moky”. Or use the CLI directly:

```bash
python3 scripts/moky.py studio me                             # balance
python3 scripts/moky.py studio create --image cover.png       # or --video clip.mp4 / --novel story.txt
python3 scripts/moky.py studio resume                         # continue after an interruption
python3 scripts/moky.py studio status                         # progress
python3 scripts/moky.py studio publish                        # submit for listing after 20 players
```

| Material | Formats | Limits |
|---|---|---|
| Images | PNG / JPG / WebP / GIF | up to 6, ≤ 20 MB each |
| Video | MP4 / MOV / WebM | one clip, ≤ 30 s, ≤ 100 MB |
| Novel | TXT / MD / PDF / DOCX | one file, ≤ 20 MB |

After acceptance the game is posted to New Releases right away with a shareable link. Listing on the home page needs 20 real players plus a review; once you have them, run `studio publish`.

中文：[README.md](README.md) · Other Moky skills: [moky-skills](https://github.com/MokyAI/moky-skills)
