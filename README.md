# The Kampung Futurist

**Marcus Goh** is 38, an engineer who left hardware, and he tests new AI on the hardest critics in Singapore: uncles at the void deck, aunties at the kopitiam, and hawkers. He is not real. I built him with Claude Code for MKTG 644 (AI-Powered Marketing) at SMU.

**[Meet Marcus](https://priest-mbai.github.io/kampung-futurist/docs/presentation/)**: 2 pages in your browser, with all 3 episodes and the prompt that started it.

| Episode | Length | What happens |
|---|---|---|
| [0: the first look](ep0-sizzle/final/kampung-futurist-15s.mp4) | 15 s | Marcus says who he is, from the void deck to the kopitiam |
| [1: how he was built](explainers/final/kampung-futurist-ep1.mp4) | 40 s | The steps behind Marcus, and how Claude Code differs from Claude in a chat |
| [2: type /init first](explainers/final/kampung-futurist-ep2.mp4) | 33 s | Why `/init` is the first command to run |

## How I built it

1. **Plan.** Claude Code asked me 1 question at a time: his look, his voice, his places. Then it wrote [who he is](docs/persona.md) and the [storyboard](docs/STORYBOARD.md).
2. **Film.** Claude Code worked in Google Flow through my browser. It made the character, the clips and the theme song. I approved every credit and every download.
3. **Edit.** Scripts cut and mix the video with ffmpeg. Remotion draws the pop-ups.
4. **Check.** Whisper wrote down every spoken word with its time, so each pop-up lands on its word. It also caught words that the AI voice said wrongly.
5. **Repeat.** I wrote notes with times. Claude Code filmed and cut again until I said yes.

## What I learned

- **Plan before you build.** Claude Code works best with a plan that I approved.
- **Make the AI check itself.** A transcript shows a wrong word that "it looks fine" does not.
- **Test with a free picture first.** In Google Flow, the agent dropped my own avatar. The direct mode kept it.

## Build the videos again

You need macOS, `ffmpeg`, Python 3 and Node 22 or later.

```bash
# 1. Graphics
cd explainers/graphics && npm install && python3 render.py && cd ..

# 2. Episodes 1 and 2
python3 sfx.py          # optional: makes the sound effects again
python3 edit.py all

# 3. Episode 0
cd ../ep0-sizzle && ./edit.sh 1.2 7.5 2.3 7.7
```

`transcribe.py` needs `pip install faster-whisper`. It downloads a model of about 460 MB on the first run.

| Folder | What is in it |
|---|---|
| `docs/` | Who Marcus is, the storyboard and the 2-page presentation |
| `ep0-sizzle/` | The clips and the edit of episode 0 |
| `explainers/` | The clips, the sound, the graphics and the edit of episodes 1 and 2 |

## Credits

Video and voice: Google Flow (Omni 1.1 Flash, Nano Banana). Music: Google Flow Music. Graphics: Remotion. Diagrams: archify. Edit: ffmpeg. Transcripts: faster-whisper. I appear through my own Flow avatar. This project is not connected with SMU, Google or Anthropic.
