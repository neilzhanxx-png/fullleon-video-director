# Fullleon Video Director

Direct AI-generated B2B product videos (vertical Shorts/Reels and long-form) that stay faithful to the real product. Workflow: storyboard → generate shot by shot (Gemini/Veo, Doubao, Kling, Seedance) → edit with ffmpeg (join, subtitles, voiceover, end card) → brand-check frame by frame → publish with honest AI disclosure.

Prompt-structure method adapted from uniqaiapp/awesome-ai-video-prompts (CC BY 4.0, https://github.com/uniqaiapp/awesome-ai-video-prompts). Note: most prompts in that collection are written to vendor guides but not yet render-tested; treat structures as starting points, not guarantees.

## Hard rules (any violation = reshoot that shot)
- Product fidelity: garment/product details (closures, cuffs, pockets, stripes, colours) locked to the reference photo. Never invent parts that are not there: hooded styles wear the hood up; styles without trousers do not gain trousers; no logo on the chest (generated text misspells).
- People: realistic and varied (face shape, age, hairstyle, build), documentary feel, no identical faces across a batch.
- Brand: spell the brand letter by letter in prompts, verify watermark/subtitles/end card frame by frame. End card = brand only, no URL, no QR code. If only the end card misspells the brand, cut the faulty segment and append a correct programmatic end card; do not discard the clip or regenerate it.
- Format: vertical 9:16 for Shorts, subtitles inside the safe zone (clear of bottom title and right-side buttons), narration and captions in the buyer's language.
- Process: sample clip approved before batching; generation inventory kept separate from upload slots; check topic inventory before generating so finished topics are never regenerated; verify generation account, quota account and target channel before spending quota.
- Disclosure: set the platform AI-generated-content disclosure honestly on every upload.

## Shot prompt structure
One copy-ready prompt per shot, in this order:
Subject (who wears what, details locked) → Action (one action completable in 5–8s) → Single camera move (move + speed + stability word, e.g. "slow stable push in, no sudden motion") → Light (direction, colour temperature) → Composition (shot size, subject position, caption space) → Continuity (what stays identical to the previous shot) → Negative constraints stated as what must not change ("keep garment details exactly as reference, no logo on chest, no extra garments").

Model differences:
- Veo / Gemini: audio in its own sentence (`Audio: ...`), dialogue as `She says: "..."`.
- Kling: one camera move per shot, 2–4 short sentences; state what stays still instead of a negative prompt.
- Seedance: label `Shot 1` / `Shot 2`, hold wardrobe, lens and light identical across shots.
- Doubao: same structure, prompt in Chinese, brand name spelled out.

Attach acceptance checks to every shot: ① details match reference ② brand spelled correctly ③ caption zone clear ④ action completes ⑤ faces not repeated. Fix only the failing shot.

## Pipeline
1. Topic: check inventory to avoid repeats; one product, one use case, title written for long-tail buyer search intent.
2. Storyboard: shot number / duration / visual / narration / caption / prompt / acceptance checks.
3. Generate shot by shot; when quota runs out, stop and report the reset time instead of silently downgrading models.
4. Edit: ffmpeg join, burn subtitles, voiceover, append correct brand end card, frame-check brand text.
5. Store finished clips as inventory with topic/channel/status; upload slots pull from inventory; verify the public link after processing.
