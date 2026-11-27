# Automated low-poly shorts with Claude: research & build guide

Research date: 2026-11-27. Based on reading the source code and notes of four open-source pipelines that people are
actually running, plus platform docs. Numbers marked *(their data)* come from creators' own logs inside those repos.

---

## 1. What "Claude automates the whole thing" really means

Nobody in these projects has Claude freely clicking around in Blender for every video. That breaks (Blender MCP users
report Claude losing track of object positions after ~30 operations). Every working pipeline uses the same trick:

> **Claude writes a small structured file (a "scene plan" / `story.json`). A fixed engine that a human built once turns
> that file into a video.** Claude never animates by hand; it fills in a template, checks a contact sheet of frames,
> fixes what it sees, and re-renders.

```
idea ──► script/storyboard ──► plan.json ──► engine renders ──► contact sheet ──► Claude fixes ──► final MP4
 (Claude)     (Claude)          (Claude)     (Three.js or      (12 frames in     (up to ~3        (+ ffmpeg:
                                              Blender)          one image)        rounds)          music, SFX,
                                                                                                    captions)
                                                         ──► title/hashtags (Claude) ──► scheduled post ──► stats
                                                                                                      └──► Claude learns
                                                                                                           what worked
```

The engine is where the human work goes. After that, each video is cheap.

---

## 2. The four reference pipelines (read their code)

| Repo | Look | Renderer | Speed | Notes |
|---|---|---|---|---|
| [gendesu4work/lowpolyanimation](https://github.com/gendesu4work/lowpolyanimation) ("Shorts Studio") | Low-poly "What if…?" explainers | **Three.js in headless Chrome** (no Blender) | "a few minutes" per video | Full loop incl. posting to 4 platforms, scheduling, comment replies, a learning loop. Windows-only paths. Best template for *low poly*. |
| [nocodehack/nocodehack-roblox-engine](https://github.com/nocodehack/nocodehack-roblox-engine) | Roblox-style characters | **Blender** | ~1 h per 60 s (preview), ~2 h (postable) on a laptop GPU | `story.json` → Blender. Has formats incl. "In this world", POV, versus. Optional ElevenLabs voices, Blotato posting. |
| [Harishisonline/rblx-animates-skill](https://github.com/Harishisonline/rblx-animates-skill) | Roblox-style narrated stories | **Blender 5.3+** | ~1.4 min render per second of video (100 s ≈ 2 h 10 min, M-series Mac mini) | The most honest one: ships its own channel metrics, competitor research and experiments. Read its `references/` folder. |
| [qualixar/brief2mp4](https://github.com/qualixar/brief2mp4) | General (82 styles incl. 3D) | HyperFrames / Three.js / Blender | varies | Generic "brief → checked MP4" skill with good self-QA scripts (OCR sweep, clutter check, contact sheets). |

### 2a. How Shorts Studio works inside (the low-poly one)

- **Claude is called headless** (`claude -p --output-format json`) with a different model and budget per job
  (`scripts/lib/claude.js`):

  | Job | Model | Budget cap per run |
  |---|---|---|
  | storyboard | opus | $0.30 |
  | make (write the scene plan) | sonnet | $0.80 |
  | revise | sonnet | $0.35 |
  | ideas batch | sonnet | $0.12 |
  | titles/tags, comment replies, checks | haiku | $0.02–0.05 |

  So roughly **$1–2 of Claude usage per finished video** at API prices (or covered by a Claude subscription when
  run through Claude Code).
- **The scene plan DSL** (`engine/PLAN.md`): 8–14 scenes of 4–7 s. Each scene picks a `set` (city, nature, interior,
  ocean, space, globe, coast, seabed), a `camera` preset + move (pushIn, orbit, rise…), `objects` by plain words
  ("person", "taxi", "dog", with count/layout/animation), `effects` (flood, quake, storm, lowGravity, impact,
  seaLevel…) and `sfx`. A big serif counter on screen changes every scene (years, %, people).
- **Assets**: a library of ~1,100 free low-poly glTF models (Kenney + Quaternius packs, CC0); the engine resolves
  "person" to a model and auto-scales to real heights.
- **Audio**: music and SFX are synthesized live with Web Audio, or mixed from a library of free sounds (Pixabay, Mixkit,
  Freesound, Kenney, incompetech) via ffmpeg. No narration by default.
- **QA**: `render.js --sample` writes one 12-frame contact sheet; Claude reads it once, fixes the plan, re-samples only
  if needed (cost-conscious).
- **Style rules** baked into the skill: 1080×1920, 30 fps, 45–90 s; headline only on first shot + end card; text kept
  out of the top 12 %, bottom 25 % and right 18 % (TikTok buttons); end card with a "send this to someone who…" share line.
- **Idea rules** (`.claude/skills/post-video/SKILL.md`): one "What if…?" line a 12-year-old gets instantly (<60 chars);
  obvious first consequence → non-obvious escalation; grounded in real science/numbers; twist in the last 10 s; a counter
  that keeps changing. Avoid real people, real tragedies, medical/financial advice, copyrighted characters.
- **Learning loop** (`scripts/lib/growth.js`, `best-times.js`): pulls views per platform, compares the top half vs
  bottom half of videos, has Claude write 3–5 rules into `trainer/STYLE.md`, which every future job reads. Posting time
  is picked from your own best slots with 25 % exploration.
- **Trainer**: you drop reference videos you like; Claude analyzes them into a style brief.

### 2b. How the Blender pipelines differ

- Claude writes `story.json` (cast, scenes, beats with timing, faces, camera hints, narration lines).
- A Python library (`shotlib.py`, `camera.py`, `anims.py`…) runs inside Blender headless
  (`blender -b --factory-startup -P script.py`) and builds the shots.
- Automated gates before the expensive render: lint the story, low-res pass with QA flags
  (`FLOAT / CLIP / HALF / CUTOFF / head cropped / eyes hidden`), a draft contact sheet, then a few full-quality look-dev stills.
- Voice: ElevenLabs API (**needs a paid tier**: library voices return 402 on free keys *(their data)*); word timings drive
  captions and mouth movement.
- Final: ffmpeg mixes voice + meme SFX + music bed (ducked under voice, −14 LUFS), burns captions, adds end card.
- Run renders **detached** on the machine; a 2-hour render must not depend on a chat session staying open.

---

## 3. What actually gets views (data, not hype)

The best data available is in `rblx-animates-skill/skills/rblx-animates/references/` (measured with yt-dlp, mostly
YouTube Shorts, Nov 2026). The patterns transfer to TikTok.

**Their own channel, honestly reported:** IG reels 1.4–2.2k views, YouTube Shorts **28–1,426 views**, ~0 shares,
0–1 comments, posting every 1–2 days *(their data)*. Automation solved production, not virality.

**The winners they measured:**

| Channel | Subs | Video | Views | Length |
|---|---|---|---|---|
| @GreenBroRants | 1.46M | Every Time You Lie You Shrink | 24.9M | 57 s |
| @itsRedBear | 35.7k | Crushes give SUPERPOWERS | 8.5M in 3 days (237× subs) | 141 s |
| @PurpleHat | 767k | Lying Makes You Shorter | 8.5M | 96 s |
| @DripDyl | 477k | 152 Shorts in 32 days, ~530M views total, 148/152 over 100k | | 136–173 s |
| Small peers (651–2.6k subs) | | "Your SHADOW Shows Your FUTURE", "My Brother's Yawns Skip The Day" | 16–28k (10–43× subs) | 29–31 s |

**Rules that separated winners from losers** *(their counts)*:
1. **Personal stake + a clock** by ~6 s (family/best friend in danger, a deadline). Whimsical no-stakes premises flop
   ("Acorns Are Money" 0.7×, "The Moon Is an Egg" 0.2×).
2. **First sentence = the rule**, with a number ("In this world, every lie makes you shrink 1 inch").
3. **Gag montage first** (3–6 funny side effects), then "Me? I'm…" at ~15 s, crisis at 35–55 s.
4. **Fast**: ~4.2 caption words/s (~250 wpm).
5. **Length**: small-channel breakouts median ~59 s. Go short to break out; long only for proven premises.
6. **Titles**: 2–6 words + 1 emoji; drop the "In This Town" prefix on the biggest ones.
7. **Endings**: a 1–8-word callback, not a viewer question. Comments come from a two-option question asked *before*
   the reveal.
8. **Volume**: leaders post 11–41/week; breakouts land about **1 in 10–40 uploads**.
9. **Series** with numbered parts and a recurring cast hold views.
10. Visible counter/countdown on screen in ~15 of 27 hits.

**Premise scoring** (produce only ≥ 20/25): mute test (rule reads in 2 s with sound off), 3× escalation, buildable
with your kit, reverse-rule climax (the underdog wins via a loophole), shareability ("bro watch this").

---

## 4. Money: what to realistically expect

| Platform | Program | Requirements | Pays |
|---|---|---|---|
| TikTok | Creator Rewards | 10k followers, 100k views/30 days, **videos > 1 minute**, original | ~$0.40–1.00 per 1k *qualified* views (third-party estimates; TikTok publishes no rate) |
| YouTube | YPP Shorts revenue | 1k subs + 10M Shorts views in 90 days (20M for new applicants from 1 Feb 2027 per the rblx repo) | ~$0.33 per 1k US Shorts views |
| YouTube | YPP tier 1 | 500 subs + 3M Shorts views / 90 days | memberships, Super Thanks, Shopping (no ad share) |
| Instagram | Subscriptions | 10k followers | fan payments |

Math: 1M TikTok views ≈ $200–700 after the qualified-views cut. Real money tends to come from **volume across
4 platforms + a hit series + brand deals**, or from selling the tooling/courses (several of these repos link affiliate
sign-ups: Blotato, ElevenLabs).

**Policy traps for a fully automated farm:**
- **Originality.** TikTok's [originality policy](https://www.tiktok.com/creator-academy/article/tiktok-originality-policy)
  makes unoriginal / mass-produced content ineligible for monetization. AI use itself is fine; *sameness* is the risk.
  Vary premises, keep a recurring character, keep a human picking ideas.
- **Videos under 60 s earn nothing on TikTok Creator Rewards.** Shorts Studio defaults to 45–90 s; aim for 61–90 s on TikTok.
- **TikTok API posting is private-only until audited.** Unaudited clients: `SELF_ONLY` only, max 5 users/24 h, accounts
  must be private, ~15 posts/day/account cap ([docs](https://developers.tiktok.com/doc/content-posting-api-reference-direct-post)).
  Audit reportedly takes days to 2 weeks. Until then: upload as drafts / post manually, or use a scheduler like Blotato/Buffer.
- **YouTube API uploads are private** until the Google project passes its audit.
- **AI labels.** TikTok requires labels on *realistic* AI content; stylized low poly arguably isn't, but the auto-label
  triggers on C2PA metadata and can't be removed once applied. Labeling is cheap insurance.
- **IP.** Roblox-style pipelines pull Roblox assets via Roblox Studio — fine for a hobby, risky for a monetized brand.
  Low poly with CC0 packs (Kenney, Quaternius) has the cleanest rights. Never use copyrighted characters.
- **Never**: buy views, engagement pods, fake comments, misleading first frames.

---

## 5. Recommended path for you

**Path A, start here: low-poly Three.js engine (Shorts Studio style).**
- Renders in minutes on any PC with Chrome, no GPU, no Blender skills.
- Low poly hides AI imperfections, and CC0 assets avoid IP problems.
- Weakness: less character acting than Blender.

**Path B, later: Blender engine** once you have a proven format and want better characters, faces and lighting.
Budget a GPU and ~1–2 h of render per minute of video.

### Your stack

| Need | Tool | Cost |
|---|---|---|
| Brain | Claude Code (`claude -p` headless for batch jobs) | Claude Pro/Max subscription, or ~$1–2 API per video |
| Renderer | Three.js + Puppeteer/Playwright headless Chrome → PNG frames → ffmpeg | free |
| 3D assets | Kenney, Quaternius, Poly Pizza (CC0 glTF) | free |
| Music/SFX | Pixabay, Mixkit, Freesound, incompetech (check each license), or synthesized | free |
| Voice (optional) | ElevenLabs API (paid tier) or recorded yourself | ~$5–22/mo |
| Posting | Official APIs after audit; Blotato/Buffer meanwhile | free–$29/mo |
| Optional live 3D | [Blender MCP](https://github.com/ahujasid/blender-mcp) (`claude mcp add blender uvx mcp-for-blender`) for look-dev, not batch production | free |

### Build order (each step is useful on its own)

1. **One video by hand-ish.** Claude writes a `plan.json`; a minimal Three.js page renders it; ffmpeg encodes 1080×1920.
   Goal: one 60–75 s "What if" short you'd actually post.
2. **The engine.** Grow the plan format: sets, camera presets, model library lookup, counter, captions in safe zones,
   end card, SFX. Add `check-plan` (lint) and `--sample` (contact sheet) so Claude can self-check.
3. **The skill.** A `.claude/skills/make-video/SKILL.md` with idea rules, the premise score, style rules and the
   check → sample → fix → render loop.
4. **Audio.** Music bed + SFX mix in ffmpeg at −14 LUFS; optional narration with word-timed captions.
5. **Posting + stats.** Start with manual upload / drafts. Apply for the TikTok Content Posting API audit early.
6. **Learning loop.** Log views per video; weekly, Claude compares top vs bottom half and updates `STYLE.md`.
   Run one experiment at a time (length, title style, hook) with ≥ 3 posts per arm.
7. **Volume.** Aim for 1–3 posts/day across TikTok, Shorts, Reels. Expect a breakout in roughly 1 of 10–40 uploads,
   if the premises follow section 3.

---

## Sources

- Pipelines: [lowpolyanimation](https://github.com/gendesu4work/lowpolyanimation) ·
  [nocodehack-roblox-engine](https://github.com/nocodehack/nocodehack-roblox-engine) ·
  [rblx-animates-skill](https://github.com/Harishisonline/rblx-animates-skill) ·
  [brief2mp4](https://github.com/qualixar/brief2mp4) · [blender-mcp](https://github.com/ahujasid/blender-mcp) ·
  [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills)
- Platform: [TikTok Content Posting API](https://developers.tiktok.com/doc/content-posting-api-reference-direct-post) ·
  [TikTok originality policy](https://www.tiktok.com/creator-academy/article/tiktok-originality-policy) ·
  [TikTok AI-generated content](https://support.tiktok.com/en/using-tiktok/creating-videos/ai-generated-content)
- Earnings estimates: [Influencer Marketing Hub](https://influencermarketinghub.com/how-much-does-tiktok-pay/) ·
  [Lilach Bullock](https://www.lilachbullock.com/how-much-does-tiktok-pay-per-1000-views/) ·
  [revid.ai (YouTube Shorts RPM)](https://www.revid.ai/blog/ai-youtube-shorts)
- Community: [AGI Hunt on the Reddit "in this world" workflow](https://agihunt.info/en/p/1a215364df79f2bf9fd8e6fb6c4) (secondhand, not opened) ·
  [Postiz on Claude animation formats](https://postiz.com/blog/claude-animation-faceless-videos) (vendor, not opened) ·
  [XDReality Blender MCP examples](https://www.xdreality.ai/blender-mcp-community-examples) ·
  [Medium: Blender MCP limits](https://medium.com/@creativeaininja/claude-drives-blender-through-mcp-now-heres-what-actually-changes-684f28f78c7b)
- Blender headless: [command-line docs](https://docs.blender.org/manual/en/4.4/advanced/command_line/arguments.html)
  (EEVEE needs a display or Xvfb; Cycles is safer headless).
