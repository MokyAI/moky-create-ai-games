# Moky 创作引擎：图片 ／ 视频 ／ 小说生成游戏

把一张图片、一段短视频或一段小说交给你的 AI 编程助手（Claude Code、Codex、Cursor 等），它会用 Moky Studio 的**普通版**生成一款可以直接玩的 AI 游戏，验收后发到 Moky 社区「新品发布」，并提交上架申请。

## 准备

1. 在 https://moky.ai/token.html 登录后点「生成令牌」，得到一个 `mkt_` 开头的个人令牌（30 天有效，可以随时撤销）。
2. 在运行 AI 助手的终端里：`export MOKY_TOKEN=mkt_…`。只把令牌交给助手，不要告诉它你的密码。
3. 账号需要开通 Moky Studio 创作者，并有足够积分：普通版一次大约 1500–2500 积分、30–60 分钟。

## 用法

把本仓库作为技能装给你的 AI 助手，然后直接说，比如：

- 「把这张图做成一个能玩的游戏，发布到 Moky」
- 「用这段 20 秒的视频做一款游戏」
- 「把我写的小说第一章做成游戏并上架」

助手也可以直接用命令行：

```bash
python3 scripts/moky.py studio me                             # 余额
python3 scripts/moky.py studio create --image cover.png       # 或 --video clip.mp4 ／ --novel story.txt
python3 scripts/moky.py studio resume                         # 中断后接着跑
python3 scripts/moky.py studio status                         # 进度
python3 scripts/moky.py studio publish                        # 满 20 位玩家后再提交上架
```

## 素材要求

| 素材 | 格式 | 限制 |
|---|---|---|
| 图片 | PNG ／ JPG ／ WebP ／ GIF | 最多 6 张，每张 20 MB 以内 |
| 视频 | MP4 ／ MOV ／ WebM | 1 段，30 秒以内，100 MB 以内 |
| 小说 | TXT ／ MD ／ PDF ／ DOCX | 1 份，20 MB 以内 |

## 上架说明

生成并验收后，游戏会马上发到社区「新品发布」，拿到可以分享的试玩地址。正式上架到首页需要满 20 位真实玩家并经运营审核；人数不够时，分享试玩地址，满了以后运行 `studio publish` 提交申请。

English: [README.en.md](README.en.md) · 其他 Moky 技能：[moky-skills](https://github.com/MokyAI/moky-skills)
