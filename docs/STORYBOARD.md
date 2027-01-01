# Kampung Futurist: Explainer Series (2 × ~30s, 16:9)

Shared across both episodes:
- **Host:** Marcus Goh (Flow character, Algieba voice), with the same styling as the sizzle reel.
- **Theme song:** one original Flow Music track (upbeat lo-fi / light Singapore street vibe), ducked under the dialogue.
- **Graphics:** made in Remotion (OpenMontage). Kinetic keyword pops, plus faithful but stylised recreations of the Claude Code UI and the workflow. They are never passed off as real screenshots.
- **Live-action rule:** laptop screens stay angled away or out of focus. AI-generated screen text is a giveaway, so real UI only appears in the graphic inserts.
- **Each clip:** Omni 1.1 Flash, 16:9, with the @Marcus Goh character reference (plus @Me for AI Priest's scenes). Every spoken line is 20 words or fewer so it fits inside a clip.

---

## EP1: "How AI Priest built me" (Claude Code vs Claude Chat)

| # | Type | Place / people | Marcus says | Graphic overlay |
|---|---|---|---|---|
| 1 | Clip | HDB void deck, morning, uncles at chess | "Eh, confession: I'm not real. My friend AI Priest built me, using Claude Code, not Claude Chat." | "NOT REAL 😉" pop · "Claude Code ≠ Claude Chat" |
| 2 | Clip | Campus study area: **AI Priest (@Me)** at a laptop, Marcus leaning in beside him | "He started with a plan. Claude interviewed him one question at a time: my look, my voice, my hook." | "Step 1 · PLAN" lower-third |
| 3 | Graphic (4s) | n/a | (music only) | Animated workflow: Plan → Interview → Persona → Flow character → Clips → ffmpeg edit → QA |
| 4 | Clip | Hawker centre, Marcus shows a phone to a hawker uncle | "Then it drove the browser, generated my scenes, and edited everything with ffmpeg, all by itself." | "drove the browser · made the clips · edited the video" ticks |
| 5 | Clip | Bus stop / MRT exit, young office worker asks Marcus | "Chat is great for thinking things through. Claude Code is for doing: it works on your actual files and tools." | Split card: CHAT = think · CODE = do |
| 6 | Clip | Back at the void deck, uncles nodding | "So which one is better? If you want to build something, Claude Code lah. Follow the Kampung Futurist!" | End card @kampungfuturist |

## EP2: "Before anything, type /init"

| # | Type | Place / people | Marcus says | Graphic overlay |
|---|---|---|---|---|
| 1 | Clip | Coworking space near a void deck, Marcus to camera | "New to Claude Code or Codex? Don't anyhow type. The very first thing: slash init." | Big "/init" slam |
| 2 | Graphic (5s) | n/a | (music + typing foley) | Terminal: `> /init` → scans folder → writes **CLAUDE.md** · Codex panel: `/init` → **AGENTS.md** |
| 3 | Clip | University library table, two students typing on laptops (screens angled away), Marcus explaining | "Init reads your project and writes a memory file, so every session starts already knowing your work." | "CLAUDE.md = project memory" callout |
| 4 | Clip | Kopitiam, the auntie from EP0 with a laptop, laughs as it works | "See? Auntie also can init. One command, and Claude knows what you're building." | "Even Auntie can init ✓" |
| 5 | Clip | Office pantry, young professional opens a laptop, Marcus gives a thumbs-up | "Then just tell it what you want, in normal English. Plan first, then build." | "1 /init → 2 plan → 3 build" stack |
| 6 | Clip | Campus outdoor walkway, Marcus to camera | "SMU Business AI kakis: open a folder, type slash init, and try Claude Code today!" | CTA card: "SMU Business AI students · try /init today" + @kampungfuturist |

**Total:** 11 clips × 15 credits ≈ 165 credits, plus one Flow Music track. That leaves headroom for a retake or two within the ~180 budget.

**QA gates (per episode):** 25–32s, 1920×1080, 24fps; dialogue never clipped at a cut; the music sits about 12–15 dB under the voice; −14 LUFS overall; a frame contact sheet checked for identity drift, garbled screen text, bad hands and any SMU-logo misuse (no logos, text only); a final listen by AI Priest.

---

## As built (Oct 2)
- **EP1** 33.45s · **EP2** 33.5s. A few seconds over 30, because the cuts land on sentence boundaries.
- **EP1 #2 "AI Priest":** **AI Priest's own avatar**, take 3 (`ep1-b-builder-v3.mp4`). The two agent-mode tries dropped the @Me reference; **direct mode** (agent off, Ingredients) kept it. A free test image confirmed it first. Quirk: AI Priest inherited Marcus's olive shirt. Takes 1–2 (stand-ins) are kept for reference.
- **EP1 #3 / EP2 #2:** the graphics play as **cutaways under Marcus's dialogue** (J-cuts), not as standalone beats.
- **EP2 #3:** the "CLAUDE.md = project memory" callout was dropped, because the /init terminal graphic says it.
- **Fixes:** the bus-stop sign ("Bus Singare") is blurred and sits under the split card; the pantry clip starts after its baked-in AI caption, and a fake-text wall paper is blurred.
- **Spend:** 177 Flow credits (11 clips × 15 + one 8s direct-mode retake at 12) + 1 Flow Music track (free tier).
