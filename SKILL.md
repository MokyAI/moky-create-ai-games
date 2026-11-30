---
name: moky-create
description: "Turn an image, a short video or a novel into a playable AI game with Moky Studio (standard tier), then post it to Moky's New Releases board and submit it for listing. Requires the user's moky.ai personal token (MOKY_TOKEN=mkt_…). Use this whenever the user wants to make a game from a picture, illustration, screenshot, clip, story, novel chapter or script, or says 图片生成游戏 / 视频生成游戏 / 小说生成游戏 / 把这张图做成游戏 / 把小说做成游戏 / 用 Moky 创作引擎做游戏 — even if they don't mention Moky Studio by name."
compatibility: "Python 3.8+ (standard library only) and network access to api.moky.ai and moky.ai."
---

# Moky Create: image / video / novel → AI game

One command takes the user's material through Moky Studio's standard-tier pipeline — analyse the material, design board, playable preview, acceptance — and then posts the game to the New Releases board and submits it for listing. The user ends up with a playable link they can share right away.

## Before you start: sign in (required)

Moky Studio runs on moky.ai, so this skill uses a **moky.ai personal token** (starts with `mkt_`), not the moky.com.cn phone token the other Moky skills use.

1. The user signs in at https://moky.ai/token.html and clicks “Create token”. Tokens last 30 days and can be revoked on the same page.
2. Ask the user to put it in the environment themselves — never ask for, type or store their password:

   ```bash
   export MOKY_TOKEN=mkt_...
   ```

3. Keep the token in `MOKY_TOKEN` only: never write it into a file, a commit or a log. If a command answers `token_invalid` / `unauthorized` (HTTP 401), ask the user for a fresh token instead of retrying.

## When to use this skill

- The user has an image (illustration, concept art, screenshot), a short video clip (≤ 30 s) or a story / novel (txt, md, pdf, docx) and wants a game made from it.
- The user wants the generated game published on Moky.

When the request is really about something else, hand over to the sibling skill instead (skill name → repo to install):

| The user wants to… | Skill | Repo |
|---|---|---|
| write or fix a web game by hand so it runs on Moky | moky-build | MokyAI/moky-build-ai-games |
| host a finished game's files on Moky | moky-deploy | MokyAI/moky-deploy-ai-games-free |
| plug a game already on their own site into Moky | moky-release | MokyAI/moky-release-ai-games-free |
| check status, stats or reports of games they published | moky-manage | MokyAI/moky-manage-my-games |
| find games to play | moky-find | MokyAI/moky-find-ai-games |

Answer the user in their own language; the tool prints Chinese, so translate what you report when the user writes in another language.

## Steps

1. Check the account and tell the user what a run costs before spending anything:

   ```bash
   python3 scripts/moky.py studio me
   ```

   A standard-tier run takes roughly **1,500–2,500 credits and 45–90 minutes** (3D and video take longer; a design board can take 20–45 minutes when Moky is busy, and after the first preview Moky may automatically run one more round — shown as 「修改 · 审核小问题」 — before it can be accepted). If Moky asks to redo the design board, or a step fails and has to be retried, it costs more — the tool stops before going over the run's budget (default 2,500, `--budget N` to change). If the balance is below ~2,500, tell the user and stop; don't start a run that can't finish. It also shows `游戏：N / max` — if the account is at its game limit, ask the user to delete an old game in Moky Studio first.

2. Start the run with exactly one kind of material (add a one-line idea if the user gave one; add `--title` only if the user named the game — otherwise Moky's suggested name is used, and you should say so in the report):

   ```bash
   python3 scripts/moky.py studio create --image cover.png [more.png …]   # up to 6 images, ≤ 20 MB each
   python3 scripts/moky.py studio create --video clip.mp4                 # one clip, ≤ 30 s, ≤ 100 MB
   python3 scripts/moky.py studio create --novel chapter1.txt             # one txt / md / pdf / docx, ≤ 20 MB
   #   optional: --idea "一句想法"  --title "游戏名"
   ```

   The command uploads the material, takes Moky Studio's recommended choices at every step (template, style, scene, play), waits for the design board and the playable preview, accepts the preview, posts it to New Releases and submits it for listing. Progress is printed to stderr and saved in `.moky-studio.json` (ids only, no token).

   The run is long. Let the command run in the foreground with a generous timeout (up to 120 minutes). If your shell caps a single command (e.g. 10 minutes), run it as `timeout 580 python3 scripts/moky.py studio create …` and then call `timeout 580 python3 scripts/moky.py studio resume` again and again until it prints the result — each call picks up where the last one stopped. If it stops — timeout, network, a closed terminal — **don't start over**; continue with:

   ```bash
   python3 scripts/moky.py studio resume
   ```

3. Confirm the final state before reporting:

   ```bash
   python3 scripts/moky.py studio status
   ```

When the user is not around to answer questions, keep Moky's recommendations, finish the run, and list what was chosen in your report.

## Report back to the user

Always tell the user:

- the **playable link** (`试玩地址`) and the game name;
- that it was **posted to the New Releases board** (新品发布);
- the **listing request** state: “submitted, waiting for review” — or, if Moky answered that the game needs 20 real players first, that they should share the link and run `python3 scripts/moky.py studio publish` once 20 people have played;
- how many credits the run used and what is left;
- honestly, what you checked yourself (e.g. whether you opened the link) and what you didn't.

## If something fails

A failed step is retried by `studio resume` (charged again; capped at 2 retries per step). If the tool says the run would go over budget (exit 4), ask the user before raising `--budget`.

If a run stops halfway, always tell the user: which step failed and the error, how many credits were used so far, that progress is saved (nothing finished will be charged again), and the exact command to continue (`studio resume`). `studio status` prints the last error and the ids to quote to support.


Look up the error code in `references/errors.md` and follow its fix. Don't loop on the same failing call; for problems only the user can fix (new token, credits, membership) stop and tell them exactly what to do. For timeouts or temporary failures, use `studio resume` — it continues from the last finished step and never re-uploads or re-charges finished steps.

## Safety

- Every run spends the user's credits: state the expected cost first, and never start a second run for the same material unless the user asks.
- Only upload material the user gave you and asked to turn into a game; don't upload unrelated files from their disk.
- Never print, store or commit the token.
