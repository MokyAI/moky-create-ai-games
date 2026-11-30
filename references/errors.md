# Error codes (moky.py studio)

| Code | Meaning | What to do |
|---|---|---|
| `token_invalid` / `unauthorized` (401) | Token missing, expired or revoked | Ask the user to create a new token at https://moky.ai/token.html and `export MOKY_TOKEN=mkt_…` |
| no `mkt_` prefix | The token is a moky.com.cn token | Studio needs a moky.ai personal token (see above) |
| `studio_need_creator` (402) | The account has no active Creator plan | The user opens Moky Studio on moky.ai and joins the Creator plan, then runs `studio resume` |
| `studio_low_credits` (402) | Not enough credits for the next step | The user tops up credits on moky.ai, then `studio resume` |
| `studio_unpaid` (402) | An earlier charge didn't go through | The user settles it in Moky Studio, then `studio resume` |
| `studio_game_limit` (409) | The account has reached its game limit | The user deletes an old game in Moky Studio, then `studio resume` |
| `studio_busy` (409) | Another step of this creation is still running | Wait a minute, then `studio resume` |
| `studio_video_long` (422) | The video is longer than 30 s | Trim the clip to ≤ 30 s and start a new run |
| `studio_bad_template` (400) | The recommended template is no longer available | Start a new run (`studio create … --new`) |
| `studio_need_confirm` (409) | The preview hasn't been accepted yet | `studio resume` (it accepts the ready preview) |
| `studio_not_ready` (409) | No finished preview yet | `studio resume` to keep waiting |
| `studio_need_reach` (409, on listing) | Listing needs 20 real players first | Share the playable link; after 20 players run `studio publish` |
| `invalid_param` (400) | A request the server didn't accept — usually a tool bug, not something the user did | Don't retry in a loop: run `studio status`, give the user the remix / design ids it prints, and report it to Moky support (or update the skill with `git pull` and run `studio resume`) |
| `studio_forbidden` (403) | The account can't use Studio | Tell the user to contact Moky support |
| `rate_limited` (429) | Too many requests | Wait the time given and retry once |
| 「开发助手处理出错」 / `design-result.json` | Moky Studio failed to produce the design board (platform side). The attempt is charged by usage | `studio resume` retries the design once more (charged again, ~600–900 credits); after 2 failures stop and send the ids from `studio status` to Moky support, asking about a refund for the failed attempt |
| 「会超过预算」 (exit 4) | A paid redo / retry would push this run over its budget (default 2,500) | Ask the user. To continue: `studio resume --budget N`; otherwise stop — finished steps stay saved |
| “超过 … 分钟还没完成” | A step is taking longer than usual | `studio resume` later; nothing is lost |
