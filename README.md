# Fullleon Video Director

An agent skill for directing AI-generated B2B product videos (YouTube Shorts / Reels) that stay faithful to the real product: storyboard first, generate shot by shot, then edit, subtitle and brand-check frame by frame.

Built and used in production by **Fullleon** — a factory making food-factory workwear and cleanroom / ESD garments:
- Food industry workwear & disposables: https://foodfullleon.com
- Cleanroom & ESD clothing: https://fullleon-esd.com / https://esdfullleon.com

## Why this skill exists
AI video models happily redesign your product: snap buttons become zippers, logos appear on chests, brand names lose a letter. For a manufacturer, a wrong detail is a wrong product. This skill encodes the checks we run on every clip before it ships.

## Core rules
- **Product fidelity first**: garment/product details locked to the reference photo; never invent parts that are not there (no added trousers, no added hood, no chest logo).
- **One shot, one action, one camera move**: each 5–8s shot does exactly one thing.
- **Brand text verified frame by frame**: generated text drops letters. If only the end card is wrong, cut it and append a correct programmatic end card instead of regenerating.
- **Subtitle safe zone**: vertical 9:16, keep the lower third clear for captions.
- **Inventory before upload**: generation and publishing are separate jobs; sample first, batch after approval.
- **Honest AI disclosure** on every upload.

## Prompt structure
Subject (details locked) → Action → Single camera move (speed + stability word) → Light → Composition (shot size, caption space) → Continuity with previous shot → Negative constraints stated as what must not change.

Model notes: Veo/Gemini — audio in its own sentence (`Audio: ...`); Kling — one camera move, 2–4 short sentences; Seedance — labelled `Shot 1 / Shot 2` with wardrobe, lens and light held identical; Doubao — same structure in Chinese.

See [SKILL.md](SKILL.md) for the full workflow and [examples-storyboard.md](examples-storyboard.md) for worked storyboards (ESD smock, food-factory apron).

## Install
Copy `SKILL.md` into your agent's skills folder (Claude Code, Cursor, Codex and compatible agents), or just read it and adapt the checklist to your own pipeline.

## Attribution & license
Prompt-structure method adapted from [uniqaiapp/awesome-ai-video-prompts](https://github.com/uniqaiapp/awesome-ai-video-prompts) (CC BY 4.0). The rest of this repository is MIT licensed — see [LICENSE](LICENSE).

---

## 中文简介
Fullleon 视频导演技能：给 B2B 产品短视频用的分镜与验收规矩——产品细节保真、一镜一动作一运镜、品牌字逐帧核、片尾拼错剪掉补正确、字幕安全区、样片先审再批量。由 Fullleon 工厂在真实生产中使用：食品工作服 https://foodfullleon.com ，洁净室/ESD服装 https://fullleon-esd.com / https://esdfullleon.com 。提示词结构方法改编自 uniqaiapp/awesome-ai-video-prompts（CC BY 4.0），其余内容 MIT 许可。
